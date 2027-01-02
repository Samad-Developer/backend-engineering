# CI/CD Pipeline Playbook (built on BookEasy)

Use this file as the standard recipe whenever I build a CI/CD pipeline for a new project. Every step below is something I actually did for BookEasy, in the order I did it.

**BookEasy stack:** TypeScript, Node, Express 5, Postgres (raw SQL, `node-pg-migrate`), pnpm, Vitest + supertest.
**Hosting:** GitHub (code, Actions, ghcr.io registry), Render (API), Neon (database), Supabase Storage (photos), Vercel (frontend).

**What the finished pipeline does:**

- Every pull request: type-check, build, run tests against a temporary Postgres, and build the Docker image (no upload).
- Every merge to `main`: all of the above, then push the image to ghcr.io, tell Render to deploy it, and check `/health`.
- `main` is protected: no direct pushes, and the checks must be green before a merge.

---

## Contents

1. [Prerequisites](#1-prerequisites)
2. [Project scripts and build config](#2-project-scripts-and-build-config)
3. [Docker files](#3-docker-files)
4. [Tests and the test database](#4-tests-and-the-test-database)
5. [Production services and settings](#5-production-services-and-settings)
6. [The workflow file](#6-the-workflow-file)
7. [Registry visibility](#7-registry-visibility)
8. [Render service](#8-render-service)
9. [Deploy hook, secret and variable](#9-deploy-hook-secret-and-variable)
10. [Branch protection](#10-branch-protection)
11. [The daily flow](#11-the-daily-flow)
12. [Verify everything](#12-verify-everything)
13. [Rollback](#13-rollback)
14. [Local Docker cleanup](#14-local-docker-cleanup)
15. [Troubleshooting](#15-troubleshooting)
16. [Checklist for a new project](#16-checklist-for-a-new-project)
17. [Security rules](#17-security-rules)
18. [Pipeline diagram](#18-pipeline-diagram)

---

## 1. Prerequisites

- [ ] Project is a git repository pushed to GitHub (`git remote -v` shows the GitHub URL).
- [ ] Find the git root: `git rev-parse --show-toplevel`. The workflow file goes at this root. BookEasy's root is `D:\bookeasy` and the app is in the `backend` subfolder, so every command in the workflow runs inside `backend`.
- [ ] Docker Desktop (Windows) works locally.
- [ ] Accounts (all used on free tiers): GitHub, Render, Neon, Supabase, Vercel.
- [ ] A lockfile (`pnpm-lock.yaml`) is committed.

---

## 2. Project scripts and build config

CI only runs commands from `package.json`. Each check needs a script.

**File:** `backend/package.json` (relevant parts)

```json
{
  "packageManager": "pnpm@<your version>",
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc -p tsconfig.build.json",
    "start": "node dist/server.js",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "migrate": "node-pg-migrate -m migrations --envPath .env --migration-file-language sql"
  }
}
```

Rules:

- `packageManager` pins the pnpm version (corepack and the CI pnpm action both read it).
- `node-pg-migrate` must be in **dependencies**, not devDependencies, because the production image installs only production dependencies and it needs the migration tool.
- The original `build` (with `noEmit`) and `start` (pointing at a `.ts` file) were broken for production. The fix is a separate build config.

**File:** `backend/tsconfig.build.json`

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": { "noEmit": false, "outDir": "dist", "rootDir": "src" },
  "include": ["src"],
  "exclude": ["src/**/*.test.ts"]
}
```

Tests live in `tests/` beside `src`, so they are never compiled into `dist`.

After any dependency change, run `pnpm install` and **commit `pnpm-lock.yaml`**. CI uses `--frozen-lockfile`, which fails if the lockfile and `package.json` disagree.

---

## 3. Docker files

**File:** `backend/.dockerignore`

```
node_modules
dist
.git
.gitignore
.env
.env.*
coverage
Dockerfile
.dockerignore
```

Why: `.env` must never enter an image, and the Windows `node_modules` must not overwrite the Linux ones.

**File:** `backend/Dockerfile` (multi-stage)

```dockerfile
# ---------- Stage 1: build (the kitchen) ----------
FROM node:24-slim AS build
WORKDIR /app
RUN corepack enable

COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile

COPY . .
RUN pnpm run build

# ---------- Stage 2: runtime (the plate) ----------
FROM node:24-slim AS runtime
WORKDIR /app
ENV NODE_ENV=production
RUN corepack enable

COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile --prod

COPY --from=build /app/dist ./dist
COPY migrations ./migrations

USER node
EXPOSE 4000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD ["node", "-e", "fetch('http://localhost:'+(process.env.PORT||4000)+'/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]

CMD ["node", "dist/server.js"]
```

Notes:

- Copy `package.json` and the lockfile **before** the source, so the install layer stays cached when only code changes.
- Exec-form `CMD` makes Node PID 1, so it receives SIGTERM and the graceful shutdown handler runs.
- The slim image has no `curl`, so the healthcheck uses Node's `fetch`.
- The app must expose a `GET /health` route that checks the database.
- Result: 649 MB single-stage became 481 MB, running as user `node`.

---

## 4. Tests and the test database

**Local test database** (in `compose.yaml`, only starts with the `test` profile):

```yaml
  test-db:
    image: postgres:17
    profiles: ["test"]
    environment:
      POSTGRES_PASSWORD: test
      POSTGRES_DB: bookeasy_test
    ports:
      - "5433:5432"
    tmpfs:
      - /var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d bookeasy_test"]
      interval: 3s
      timeout: 3s
      retries: 10
```

```powershell
docker compose --profile test up -d test-db
pnpm test
docker compose --profile test stop test-db
```

How the tests load their settings:

- `tests/helpers/load-test-env.ts` loads `.env.test` and refuses to run unless the database host is local and the database name ends in `_test`.
- `.env.test` is **gitignored**, so CI does not have it. CI gives the same values through the workflow's `env:` block (safe, they are throwaway values). If the file is missing, the loader keeps the environment variables that are already set.
- `tests/global-setup.ts` runs the migrations (`pnpm migrate up`) before the tests.
- CI uses port **5432** for the database (no other Postgres on the runner). Locally it is 5433 to avoid a clash with a Windows Postgres.

Result: 7 test files, 27 tests.

---

## 5. Production services and settings

### 5.1 Fresh secrets

Never reuse a secret that was ever pasted into a chat or committed. Generate a new JWT secret:

```powershell
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

It prints a 96-character random string. Store it only in a password manager or local notes, never in git.

In Neon, reset the database password if it was ever exposed, and copy the connection string (use the **direct** one, host name without `-pooler`, ending with `?sslmode=require`).

### 5.2 Run migrations on the production database

Run from the `backend` folder. The `Read-Host` trick keeps the password out of the command and the terminal history.

```powershell
$env:DATABASE_URL = Read-Host "Neon URL"
```

The words in quotes are only the **label**. The terminal then waits and you **paste the URL at the prompt**. Never put the URL inside the quotes.

```powershell
pnpm migrate up
```

Expected: it applies all migrations (4 for BookEasy). If it says **"No migrations to run!"**, it connected to the wrong (local) database. Stop and fix.

```powershell
Remove-Item Env:DATABASE_URL
```

Then check the tables in the Neon console. For BookEasy: `users`, `venues`, `venue_slots`, `bookings`, `refresh_tokens`, `venue_images`, `pgmigrations`.

### 5.3 Create the production admin

Run the admin script from the laptop against Neon with the same `Read-Host` trick (the production image has no `tsx`, and Render's free plan has no shell).

### 5.4 Production environment variables

Set these in the **host's** settings (Render), typing each secret yourself:

| Variable | Value |
|---|---|
| `DATABASE_URL` | Neon string with `sslmode=require` |
| `DB_SSL` | `true` |
| `DB_SSL_REJECT_UNAUTHORIZED` | `true` |
| `JWT_ACCESS_SECRET` | the new 96-character secret |
| `FRONTEND_ORIGIN` | exact address of the frontend (CORS) |
| `TRUST_PROXY_HOPS` | `1` (API sits behind one proxy) |
| `STORAGE_ENDPOINT`, `STORAGE_REGION`, `STORAGE_ACCESS_KEY_ID`, `STORAGE_SECRET_ACCESS_KEY`, `STORAGE_BUCKET`, `STORAGE_PUBLIC_URL` | from the Supabase Storage settings |
| `NODE_ENV` | `production` (the image already sets it) |
| `PORT` | **do not set on Render**, it provides its own and the app reads it |

---

## 6. The workflow file

**Path:** `<git root>/.github/workflows/ci.yml`

Rules about paths:

- `.github/workflows/` is fixed and must be at the repository root.
- The file name is free (`ci.yml`, `main.yaml`, any `.yml` or `.yaml`).
- Keywords (`on`, `jobs`, `steps`, `uses`, `run`, `with`, `needs`, `if`, `env`, `services`, ...) are fixed and case-sensitive. Job names, step names and variable names are my choice.
- YAML: spaces only, never tabs.

```yaml
# CI and deploy pipeline for BookEasy
name: CI

# ---------------------------------------------------------------
# TRIGGERS
#   push to main  -> full pipeline: checks + test + image + deploy
#   pull request  -> checks + test + image (build only, no upload)
# Pushes to other branches with no PR do nothing.
# ---------------------------------------------------------------
on:
  push:
    branches: [main]
  pull_request:

# Every `run:` step starts inside the backend folder
# (the app lives in a subfolder of the repo root).
defaults:
  run:
    working-directory: backend

jobs:
  # =============================================================
  # JOB 1: checks - does the code type-check and build?
  # Runs on its own fresh machine, in parallel with `test`.
  # =============================================================
  checks:
    runs-on: ubuntu-latest
    steps:
      # The runner starts empty. This downloads the code.
      # On a PR it gets a temporary merge of the PR into main.
      - name: Get the code
        uses: actions/checkout@v4

      # Version is read from "packageManager" in package.json.
      # `uses:` steps ignore `defaults`, so the path is explicit.
      - name: Install pnpm
        uses: pnpm/action-setup@v4
        with:
          package_json_file: backend/package.json

      # `cache: pnpm` keeps downloaded packages between runs.
      - name: Install Node
        uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: pnpm
          cache-dependency-path: backend/pnpm-lock.yaml

      # Strict install: fails if the lockfile and package.json disagree.
      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Type-check
        run: pnpm typecheck

      # Proves the production build compiles (output is thrown away).
      - name: Build
        run: pnpm build

  # =============================================================
  # JOB 2: test - run the tests against a temporary Postgres.
  # =============================================================
  test:
    runs-on: ubuntu-latest

    # A container GitHub starts BEFORE the steps and deletes after the job.
    # Steps reach it on localhost:5432.
    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_PASSWORD: test
          POSTGRES_DB: bookeasy_test
        ports:
          - 5432:5432
        # Healthcheck: GitHub waits until Postgres is ready before the steps.
        options: >-
          --health-cmd "pg_isready -U postgres -d bookeasy_test"
          --health-interval 5s
          --health-timeout 3s
          --health-retries 10

    # Same values as the local .env.test (which is gitignored).
    # Throwaway values only, never real secrets. Quoted because
    # environment variables are always text.
    env:
      NODE_ENV: test
      DATABASE_URL: postgres://postgres:test@localhost:5432/bookeasy_test
      DB_SSL: "false"
      JWT_ACCESS_SECRET: ci-only-test-secret-change-me-0123456789abcdef
      FRONTEND_ORIGIN: http://localhost:3000
      RATE_LIMIT_SIGNUP_MAX: "1000"
      RATE_LIMIT_LOGIN_MAX: "1000"

    steps:
      - name: Get the code
        uses: actions/checkout@v4

      - name: Install pnpm
        uses: pnpm/action-setup@v4
        with:
          package_json_file: backend/package.json

      - name: Install Node
        uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: pnpm
          cache-dependency-path: backend/pnpm-lock.yaml

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      # Vitest global setup runs the migrations first, then the tests run.
      # The API runs directly on the runner; only the database is a container.
      - name: Run tests
        run: pnpm test

  # =============================================================
  # JOB 3: image - build the Docker image from backend/Dockerfile.
  # Waits for both jobs above to pass (`needs`).
  # On a PR: builds only (catches a broken Dockerfile).
  # On main: builds AND pushes to ghcr.io.
  # =============================================================
  image:
    needs: [checks, test]
    runs-on: ubuntu-latest

    # The automatic GITHUB_TOKEN may write to ghcr.io only with this.
    permissions:
      contents: read
      packages: write

    steps:
      - name: Get the code
        uses: actions/checkout@v4

      # Docker's modern builder (needed for the cache settings below).
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      # Login only on a push. GITHUB_TOKEN is created by GitHub for each run,
      # so no token is created or stored by me.
      - name: Log in to ghcr.io
        if: github.event_name == 'push'
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      # Builds the image name and tags, lowercased (registries require it).
      # Result: ghcr.io/<owner>/<repo>-api:latest and :sha-<commit>
      - name: Work out image name and tags
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository }}-api
          tags: |
            type=sha
            type=raw,value=latest

      # `context: backend` = the folder with the Dockerfile (found automatically).
      # `push:` is true only for a push event, so a PR builds but uploads nothing.
      - name: Build (and push on main)
        uses: docker/build-push-action@v6
        with:
          context: backend
          push: ${{ github.event_name == 'push' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # =============================================================
  # JOB 4: deploy - only on a push to main, after the image is pushed.
  # =============================================================
  deploy:
    needs: [image]
    if: github.event_name == 'push'
    runs-on: ubuntu-latest

    # This job has no checkout, so the "backend" folder does not exist.
    # Override the file-level default.
    defaults:
      run:
        working-directory: .

    steps:
      # Image-backed Render services do NOT redeploy by themselves when a new
      # image appears under the same tag. The secret deploy hook triggers it.
      # --fail makes the step fail (red) if Render answers with an error.
      - name: Tell Render to deploy the new image
        env:
          DEPLOY_HOOK_URL: ${{ secrets.RENDER_DEPLOY_HOOK_URL }}
        run: curl --fail --silent --show-error "$DEPLOY_HOOK_URL"

      # Wait for the new version to start, then poll /health.
      # Limit: proves the service is UP, not that the NEW version answers
      # (Render keeps the old one running until the new one is ready).
      - name: Wait, then check the app is healthy
        env:
          HEALTH_URL: ${{ vars.HEALTH_URL }}
        run: |
          sleep 45
          for i in 1 2 3 4 5 6 7 8; do
            if curl --fail --silent --show-error --max-time 30 "$HEALTH_URL"; then
              echo
              echo "App is healthy"
              exit 0
            fi
            echo "Attempt $i failed, retrying in 15 seconds..."
            sleep 15
          done
          echo "App did not become healthy"
          exit 1
```

How the jobs relate:

- `checks` and `test` run **in parallel**, each on its own fresh machine. Jobs share **no files**. `needs` only controls order.
- `image` starts only when both are green. `deploy` starts only when `image` is done.
- Jobs named `checks` and `test` are also the names required by branch protection (section 10).

---

## 7. Registry visibility

After the first push to `main`, the image appears under **Packages** in the right sidebar of the repository (`bookeasy-api`, tags `latest` and `sha-...`).

New packages start **private**. For a simple Render setup make it public: open the package, **Package settings**, **Change visibility**, **Public**. The image contains no secrets (they come from environment variables), only compiled code. (The alternative is keeping it private and giving Render a token with `read:packages`.)

Inspect an image on the laptop:

```powershell
docker pull ghcr.io/<owner-lowercase>/<repo>-api:latest
docker run --rm -it ghcr.io/<owner-lowercase>/<repo>-api:latest sh
```

Inside: `ls`, `ls dist`, `whoami` (should be `node`), `ls -a` (no `.env`). `docker history <image>` shows the layers.

---

## 8. Render service

1. Sign in to Render with GitHub (it may ask for a card, check the sign-up page).
2. **New → Web Service → Existing Image** (not a Git repository).
3. Image URL (lowercase): `ghcr.io/<owner>/<repo>-api:latest`
4. Region: the one closest to the database (Neon us-east-2 means Ohio).
5. Instance type: **Free**.
6. Do **not** add a Render Postgres database (the database is Neon).
7. Add the environment variables from section 5.4.
8. Health check path: `/health`.
9. Start command: **leave empty** (the image has its own `CMD`).
10. Create the service and watch the **Logs** until the status is **Live**.
11. Open `https://<service>.onrender.com/health`. Expected: `"db": "up"`.

Free plan note: the service sleeps after about 15 minutes of no traffic, and the first request then takes around a minute.

Then verify end to end: the frontend (Vercel) calls the live API. Set `FRONTEND_ORIGIN` to the exact frontend address (CORS).

---

## 9. Deploy hook, secret and variable

1. **Render:** service **Settings → Deploy → Deploy Hook**, copy the URL. It is a **secret**.
2. **GitHub:** repository **Settings → Secrets and variables → Actions → Secrets tab → New repository secret**
   - Name: `RENDER_DEPLOY_HOOK_URL` (exactly)
   - Value: the hook URL
3. **GitHub:** same page, **Variables** tab (not Secrets, it is not secret) **→ New repository variable**
   - Name: `HEALTH_URL`
   - Value: `https://<service>.onrender.com/health`

Secrets vs variables: secrets are hidden in logs and used for sensitive values. Variables are plain values. A value in the wrong tab (or in Dependabot or Environment secrets) reads as **empty** in the workflow.

If the hook URL leaks, regenerate it in Render and update the GitHub secret.

---

## 10. Branch protection

Without it, anyone with write access can push straight to `main`, and CI only reports **after** the bad code is already there.

**GitHub → Settings → Rules → Rulesets → New ruleset → New branch ruleset** (or Settings → Branches → Add branch protection rule):

- Target: the `main` branch.
- **Require a pull request before merging** (set required approvals to `0` when working alone, since you cannot approve your own PR; use 1 or 2 in a team).
- **Require status checks to pass:** add `checks` and `test`.
- Bypass: turn **off** any "administrators can bypass" option so it applies to you too.

Notes:

- The required check names must match the **job names** in the workflow. If a job is renamed, update the rule or merges stay blocked.
- On a free plan, rules may not be enforced on **private** repositories. Check that the page does not say the feature is unavailable.
- Optional: **Settings → General → Automatically delete head branches**.

---

## 11. The daily flow

```powershell
git switch main
git pull
git switch -c my-change         # new branch, main stays clean
# ...edit files...
git status
git add <files>
git commit -m "Describe the change"
git push -u origin my-change    # uploads the branch, prints a PR link
```

1. On GitHub click **Compare & pull request**, then **Create pull request**.
2. `checks`, `test` and `image` (build only) run. `deploy` is skipped.
3. The **Merge** button stays blocked until the required checks are green.
4. Merge. The merge is a push to `main`, so all four jobs run and Render deploys.
5. Delete the branch (the GitHub button or `git push origin --delete my-change`), then locally:

```powershell
git switch main
git pull
git branch -d my-change         # deletes only the LOCAL copy; -d refuses if not merged
```

What runs when:

| Event | Jobs |
|---|---|
| Pull request opened or updated | `checks`, `test`, `image` (build only) |
| Push to `main` (a merge) | `checks`, `test`, `image` (push), `deploy` |
| Push to another branch, no PR | nothing |

On a PR, GitHub tests a **temporary merge** of the PR into `main`, so the whole project is checked as it would look after the merge. A PR from a fork runs without access to secrets.

---

## 12. Verify everything

- [ ] **Actions** tab shows a green run.
- [ ] **Packages** shows the image with `latest` and a `sha-...` tag.
- [ ] The Render dashboard shows a new deploy triggered by the hook.
- [ ] `/health` on the Render address returns `"db": "up"`.
- [ ] A test PR shows the Merge button blocked until the checks are green.
- [ ] A direct push to `main` is rejected.

---

## 13. Rollback

If a release is bad, get the old version running first, then fix the code.

1. **Fastest:** Render dashboard, the service's **Events/Deploys** list, **Rollback** to the previous good deploy. (The old image must still be in the registry, which the `sha-...` tags keep.)
2. **From the terminal**, deploy a specific tag through the hook. Find the good tag under **Packages**:

```powershell
$hook = Read-Host "Deploy hook URL"
Invoke-RestMethod -Method Post -Uri "$hook&imgURL=ghcr.io%2F<owner>%2F<repo>-api%3Asha-abc1234"
```

   `%2F` is `/` and `%3A` is `:`. The hook URL already contains `?key=...`, so append with `&`.
3. **Then fix `main`:** on the bad PR click **Revert** and merge the revert PR. Until then the `latest` tag still points at the bad image.

---

## 14. Local Docker cleanup

```powershell
docker ps -a                       # look for old manual containers
docker rm -f db bookeasy-api       # old manual ones only (data is in the volume)
docker network rm bookeasy-net     # unused network from manual runs
docker volume ls                   # KEEP bookeasy-pgdata
docker volume rm <long-hash-name>  # only the anonymous leftovers, by name
docker rmi bookeasy-api:1.0        # old first image
```

Never run `docker volume prune` blindly or `docker compose down -v` (it deletes the data volume).

---

## 15. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `curl: option : blank argument where content is expected` | The secret is empty in the workflow | Name must be exactly `RENDER_DEPLOY_HOOK_URL`; it must be a **repository secret** (not Variables, Dependabot or Environment) in the right repo; then **Re-run failed jobs** |
| Migration says `ECONNREFUSED` on a local port | `Read-Host "<the URL>"`: the URL was typed as the label, so the variable stayed empty | Use `Read-Host "Neon URL"` and paste the value at the prompt |
| Migration says "No migrations to run!" on the production DB | It connected to the local database | Stop, check `DATABASE_URL` was set in this terminal |
| Reset a password / secret that was pasted in chat | Any pasted secret is burned | Reset or rotate it, never paste secrets again |
| `deploy` job fails with "No such file or directory" | It has no checkout, so `backend` does not exist | Keep the job-level `defaults: run: working-directory: .` |
| Image push fails with 403 / `permission_denied` | Missing write permission | `permissions: packages: write` on the `image` job; check repo **Settings → Actions → General → Workflow permissions** |
| Image name rejected (uppercase) | Registries need lowercase | Use `docker/metadata-action` (it lowercases) |
| Pipeline green but Render runs old code | Render does not auto-redeploy image services | The deploy hook step; the image URL in Render must match the pushed name |
| Render cannot pull the image | Package is private | Make it public or give Render a `read:packages` token |
| `401` from the deploy hook | Hook regenerated in Render | Update the GitHub secret |
| Merge stays blocked forever | Required check names do not match job names | Update the ruleset |
| Compose: `failed to read .env: unexpected character "/"` | `//` comments in `.env` | Use `#` |
| CORS errors from the frontend | `FRONTEND_ORIGIN` wrong | Set it to the exact frontend address |
| First request after a while is very slow | Free plan sleeps when idle | Normal |
| `typescript-eslint` will not install with TypeScript 7 | It does not support the TS 7 API yet | Use Oxlint, or skip linting |
| Workflow does nothing / shows an error | YAML indentation, tabs, or a misspelled keyword | Spaces only; check spelling against the GitHub Actions docs; the VS Code "GitHub Actions" extension helps |

---

## 16. Checklist for a new project

1. Find the git root; decide the workflow path and whether a `working-directory` is needed.
2. Add scripts: `typecheck`, `build`, `test` (and `lint` if wanted). Commit the lockfile.
3. Write the `Dockerfile` (multi-stage, non-root, healthcheck) and `.dockerignore`.
4. Add a `/health` route that checks the database.
5. Tests: throwaway env values in the workflow `env:`; service container for the database.
6. Copy the workflow from section 6 and change: working directory, Node version, service image and database name, env values, job names if any.
7. Create the production database; run migrations with the `Read-Host` trick; create fresh secrets.
8. Push to `main`; confirm the package appears; set visibility.
9. Create the Render service (image URL, env vars, health path `/health`, no start command).
10. Add the deploy hook secret and the `HEALTH_URL` variable.
11. Create the branch protection ruleset (required checks = job names).
12. Practise one PR; verify section 12.
13. Keep the rollback steps at hand.

---

## 17. Security rules

- Never put real secrets in the Dockerfile, the image, git or the workflow file. Production values live in the host's and GitHub's secret settings.
- The values in `ci.yml` `env:` are throwaway test values only.
- `.dockerignore` blocks `.env` from the image.
- Type registry and cloud credentials yourself in your own terminal. Never paste tokens, passwords, connection strings or hook URLs into chat.
- Use `Read-Host` for secrets in PowerShell so they do not enter command history.
- If a secret leaks, rotate it immediately (database password, JWT secret, deploy hook, tokens).
- Run containers as a non-root user.
- The deploy hook URL is a secret.

---

## 18. Pipeline diagram

```
DEVELOPER (laptop)
  git switch -c my-change
  edit code -> git commit -> git push -u origin my-change
        |
        v
GITHUB: Pull Request  (my-change  ->  main)
        |
        |   workflow runs on "pull_request" (tests a temporary merge with main)
        v
 +-----------------------+   +--------------------------------+
 |  JOB checks           |   |  JOB test                      |   (in parallel,
 |  machine 1            |   |  machine 2                     |    separate fresh
 |  install              |   |  Postgres service container    |    machines)
 |  typecheck            |   |  install, migrations,          |
 |  build                |   |  27 tests                      |
 +-----------+-----------+   +----------------+---------------+
             |                                |
             +---------- both green ----------+
                              |
                              v
               +------------------------------+
               |  JOB image                   |
               |  build from backend/Dockerfile|
               |  PR: build only, no upload   |
               +------------------------------+
                              |
                              v
   RULESET on main: Merge button is blocked until checks + test are green
                              |
                         MERGE to main
                              |
                              |   a merge is a push to main -> full pipeline again
                              v
 +-----------------------+   +--------------------------------+
 |  JOB checks           |   |  JOB test                      |
 +-----------+-----------+   +----------------+---------------+
             +---------- both green ----------+
                              |
                              v
               +------------------------------------------+
               |  JOB image                               |
               |  login (automatic GITHUB_TOKEN)          |
               |  build + PUSH to ghcr.io                 |
               |  tags: latest + sha-<commit>             |
               +--------------------+---------------------+
                                    |
                                    v
                       +-------------------------+
                       |  ghcr.io  (Packages)    |
                       |  <owner>/<repo>-api     |
                       +------------+------------+
                                    |
                                    v
               +------------------------------------------+
               |  JOB deploy                              |
               |  1. curl the secret Render deploy hook   |
               |  2. wait 45 s, poll /health (8 tries)    |
               +--------------------+---------------------+
                                    |
                                    v
                       +-------------------------+
                       |  RENDER (free plan)     |
                       |  pulls image :latest    |
                       |  runs the container     |
                       |  with production env    |
                       +------+-------------+----+
                              |             |
                              v             v
                    +-----------------+  +---------------------------+
                    |  NEON Postgres  |  |  SUPABASE Storage (photos)|
                    +-----------------+  +---------------------------+
                              ^
                              |
                    +-------------------------+
                    |  VERCEL frontend        |
                    |  calls the Render API   |
                    +-------------------------+

ROLLBACK: Render "Rollback" or the deploy hook with &imgURL=<older sha tag>,
          then Revert the bad PR on GitHub.
```
