# What is CI/CD?

CI/CD is a software development practice that automates the process of integrating, testing, building, and deploying code. Continuous Integration ensures that code changes are automatically tested whenever developers push code or create pull requests. Continuous Delivery or Deployment automates the process of preparing or releasing those changes to staging or production environments. It helps teams release software faster, more reliably, and with fewer manual errors.
---

## The big picture

```
 push / pull request
        │
        ▼
 ┌──────────────── CI (is the code good?) ────────────────┐
 │ install → lint → typecheck → build → test               │
 └────────────────────────────┬───────────────────────────┘
                              │ all green
                              ▼
 ┌──────────────── CD (ship the good code) ───────────────┐
 │ build image → tag → push to registry → deploy → verify  │
 └────────────────────────────────────────────────────────┘
```

**One sentence each**
- **CI** answers: "Is this change safe to merge?"
- **CD** answers: "How do I get this safe change to users, the same way every time?"

---

## CI: what it does

CI runs on every push and every pull request, on a fresh machine (a runner), and stops the pipeline at the first failure.

| Check | What it does | What it catches |
|---|---|---|
| **Get the code** | Checks out the pushed commit (for a PR: a temporary merge of the PR into the target branch) | Makes sure we test exactly what would be merged |
| **Install with a locked lockfile** (`pnpm install --frozen-lockfile`) | Installs the exact dependency versions | Lockfile out of sync, "works on my machine" version drift |
| **Lint** (ESLint) | Reads the code for risky patterns | Unused variables, missing `await`, likely bugs, bad practices |
| **Format check** (Prettier) | Checks the code style | Inconsistent formatting that causes noisy diffs |
| **Typecheck** (`tsc --noEmit`) | Checks types in the whole project | Type errors, even in files nobody opened |
| **Build** | Compiles the code like production does | Code that does not compile, wrong build config |
| **Unit and API tests** | Runs the test suite (e.g. Vitest + supertest) | Broken behaviour, regressions |
| **Tests against a real dependency** | Starts a temporary Postgres container, runs migrations, runs tests | Bad SQL, broken migrations, wrong queries |
| **Docker image build** | Builds the image without deploying | A broken Dockerfile |
| **Dependency audit** (`pnpm audit`) | Checks packages against known vulnerabilities | Insecure dependencies |
| **Secret scanning** | Looks for committed passwords and keys | Leaked secrets |

**If any step fails:** the run stops, the pull request shows a red ❌, and nothing moves forward.

---

## CD: what it does

CD starts only after CI passes, usually only on the main branch.

| Step | What it does | What it catches or guarantees |
|---|---|---|
| **Build the artifact** | Builds the Docker image from the Dockerfile | The exact thing that will run is created once |
| **Tag a version** | Tags the image with the commit ID (and e.g. `latest`) | You can trace every release to its code and roll back to it |
| **Push to a registry** | Uploads the image (e.g. to ghcr.io) | One stored, ready-to-run package for all environments |
| **Deploy to staging** | Runs the new version in a test environment | Problems that only appear in a real environment |
| **Run database migrations** | Updates the database structure | Schema and code staying in sync |
| **Smoke test / health check** | Calls an endpoint such as `/health` after the deploy | An app that builds fine but cannot start (missing env var, cannot reach the database) |
| **Deploy to production** | Runs the new version for users | The release happens the same way every time, with no manual steps |
| **Rollback** | Returns to the previous image if the new one is unhealthy | Limits the damage of a bad release |
| **Notify** | Tells the team the result (Slack, email) | Failures are not silent |

**Delivery vs Deployment**
- **Continuous Delivery:** every good change is automatically *ready* to release, and a human approves the final step.
- **Continuous Deployment:** every good change goes live automatically, with no human step.

---

## My BookEasy pipeline: what is covered

| Area | Status |
|---|---|
| Get code, install with frozen lockfile | Done |
| Typecheck and build | Done |
| Tests against a temporary Postgres service container | Done |
| Build the Docker image and push it to ghcr.io (main only) | Done |
| Deploy to a host (Render) | Done manually |
| Lint and format check | Not yet |
| Build the image on pull requests | Not yet |
| Branch protection (require a PR and green checks) | Not yet |
| Automatic deploy after the image job | Not yet |

---

## When does the pipeline run?

| Event | Result |
|---|---|
| Push to `main` | Checks, tests, and the image is published |
| Pull request opened or updated | Checks and tests only (no image) |
| Push to another branch without a PR | Nothing runs |

**Pull request flow:** branch → push → open PR → CI runs → fix red / merge green → merge to `main` → image is published.

---

## Key terms

- **Pipeline / workflow:** the automated process, described in a YAML file (`.github/workflows/`).
- **Trigger:** what starts it (`on: push`, `pull_request`).
- **Job:** a group of steps on one fresh machine. Jobs do not share files.
- **Step:** one command (`run`) or one ready-made action (`uses`).
- **Runner:** the temporary machine that runs a job.
- **Service container:** a temporary container (e.g. Postgres) started for a job.
- **Artifact / image:** the packaged result that CD ships.
- **Registry:** storage for images (ghcr.io, Docker Hub, ECR).
- **Secret:** a value stored outside the code (tokens, passwords), never committed.

---

## Why teams do it

- Bugs are found in minutes, not after release.
- Every release follows the same steps, so there are fewer human mistakes.
- Releases are small and frequent, so each one is easier to fix or roll back.
- Nobody depends on "it works on my machine".