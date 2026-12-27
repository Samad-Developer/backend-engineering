# Docker: The Complete Guide (for a full-stack developer)

> Written from my own learning path with the BookEasy project (TypeScript, Node, Express, Postgres).
> How to use this file: read **Part 1-2** once to understand the ideas, then use **Part 14 (cheat sheet)** and **Part 15 (troubleshooting)** whenever you forget something.

---

## Table of contents

1. [What is Docker and why it exists](#1-what-is-docker-and-why-it-exists)
2. [The foundation: kernel, OS, WSL2, Docker Desktop](#2-the-foundation-kernel-os-wsl2-docker-desktop)
3. [The core concepts (the vocabulary)](#3-the-core-concepts-the-vocabulary)
4. [Dockerfile in depth](#4-dockerfile-in-depth)
5. [Images, layers and the build cache](#5-images-layers-and-the-build-cache)
6. [Containers: running and inspecting](#6-containers-running-and-inspecting)
7. [Networking](#7-networking)
8. [Volumes and data](#8-volumes-and-data)
9. [Running migrations in Docker](#9-running-migrations-in-docker)
10. [Docker Compose](#10-docker-compose)
11. [Production-ready images: multi-stage, non-root, healthcheck](#11-production-ready-images)
12. [pnpm lockfile and reproducible installs](#12-pnpm-lockfile-and-reproducible-installs)
13. [Registries: tag, push, pull, login](#13-registries-tag-push-pull-login)
14. [Command cheat sheet](#14-command-cheat-sheet)
15. [Troubleshooting (errors I really hit)](#15-troubleshooting-errors-i-really-hit)
16. [Secrets and security rules](#16-secrets-and-security-rules)
17. [How Docker connects to testing, CI/CD and deployment](#17-how-docker-connects-to-testing-cicd-and-deployment)
18. [Interview questions with short answers](#18-interview-questions-with-short-answers)
19. [What I have not covered yet](#19-what-i-have-not-covered-yet)

---

## 1. What is Docker and why it exists

### The problem

Say you join a team that builds a to-do app. It has a Node.js backend, a React frontend and a database. Before you can work on it, you need the right version of Node.js, the right database and every library the app depends on.

Then the questions start:

- Is your Node.js the same version as your teammates'? As the CI server's? As production's?
- What happens to the other project on your laptop that needs an older Node.js?
- Each difference is a chance for the app to **work on one machine and fail on another**.

This is the famous problem: **"it works on my machine."**

### The old answer: virtual machines (VMs)

Before Docker, the usual fix was a virtual machine: ship the entire computer, with a full operating system and your app installed (VMware, VirtualBox, AWS EC2 instances).

It gives real isolation, but:

- Every VM carries a full OS, so it is **gigabytes** in size.
- It takes **minutes** to boot.
- It reserves a lot of RAM and CPU, so it is **expensive**.
- Ten apps means ten full operating systems.

### The Docker answer: containers

> **Docker** is an open-source platform that packages an application and all its dependencies into a lightweight, standardized unit called a **container**.

A container packages the app together with everything it needs to run, so it runs **the same way on every machine that has Docker**: a developer laptop, a test server or a cloud cluster.

### Containers vs virtual machines

```
VIRTUAL MACHINES                          CONTAINERS
┌─────────┐ ┌─────────┐ ┌─────────┐       ┌─────────┐ ┌─────────┐ ┌─────────┐
│  App A  │ │  App B  │ │  App C  │       │  App A  │ │  App B  │ │  App C  │
│  Libs   │ │  Libs   │ │  Libs   │       │  Libs   │ │  Libs   │ │  Libs   │
│ Guest OS│ │ Guest OS│ │ Guest OS│       └────┬────┘ └────┬────┘ └────┬────┘
└────┬────┘ └────┬────┘ └────┬────┘       ┌────┴───────────┴───────────┴────┐
┌────┴───────────┴───────────┴────┐       │        Docker Engine            │
│          Hypervisor             │       ├─────────────────────────────────┤
├─────────────────────────────────┤       │   ONE shared host OS kernel     │
│   Host OS + hardware            │       │   Host OS + hardware            │
└─────────────────────────────────┘       └─────────────────────────────────┘
```

| | Virtual machine | Container |
|---|---|---|
| Kernel | Its own guest OS and kernel | **Shares the host kernel** |
| Size | Gigabytes | Megabytes (tens to hundreds) |
| Start time | Minutes | Seconds |
| Isolation | Very strong (separate OS) | Strong (walls built from kernel features) |
| Resource use | Heavy | Light |

### Why developers love it

1. **Portability:** runs anywhere (laptop, cloud, on-prem servers).
2. **Consistency:** same behaviour in development, testing and production.
3. **Lightweight:** no full OS per app, containers share the host kernel.
4. **Scalability:** ideal for microservices and orchestrators like Kubernetes.
5. **Efficiency:** starts in seconds, uses fewer resources.

### What happens if we do not use Docker?

- New teammates lose hours or days setting up the project.
- Bugs appear only on some machines or only in production.
- Upgrading Node on one project breaks another.
- Deployment becomes a long list of manual steps that people forget.

### Is Docker for frontend or backend?

Both can use it, but it matters **most for backend and full-stack work**: APIs, databases, queues, caches. A frontend is mostly static files after the build, so it is often deployed to a static host without Docker. Your Express API plus Postgres is the classic Docker use case.

---

## 2. The foundation: kernel, OS, WSL2, Docker Desktop

Understanding these terms removes most of the confusion about Docker on Windows.

### Kernel, OS, distro

| Term | Simple meaning |
|---|---|
| **Kernel** | The core of the OS. It talks to the hardware (CPU, RAM, disk, network). |
| **OS** | Kernel plus tools, shell, libraries. Windows, macOS, Linux. |
| **Linux** | Technically only the **kernel**. |
| **Distro** | A complete OS built around the Linux kernel. **Ubuntu** is a distro (Linux kernel plus apt, bash, a package set). Others: Debian, Alpine, Fedora. |

### Why servers run Linux

Linux is free, stable, light, secure, scriptable and has no license cost per server. Almost all cloud servers run it, which is why Docker was built around Linux features.

### Why Docker needs Linux

Containers are built from two Linux kernel features:

- **Namespaces:** each container gets its own private view of processes, network, filesystem and users.
- **cgroups:** limit how much CPU and RAM a container may use.

So **a container is just a normal Linux process with walls around it.** It is not a tiny computer.

### Where Windows fits: WSL2

Windows has no Linux kernel, so Docker Desktop uses **WSL2 (Windows Subsystem for Linux 2)**: a real Linux kernel running inside a very light VM, shared by all your WSL distros.

```
Windows laptop
└── WSL2 (one real Linux kernel in a light VM)
    ├── Ubuntu distro        (you can open this)
    └── docker-desktop distro (hidden, runs the Docker Engine)
           └── your containers  → all borrow the SAME kernel
```

### Proof that containers share the kernel

```bash
uname -r                          # in Ubuntu (WSL)
docker run --rm alpine uname -r   # inside an Alpine container
```

Both print the **same kernel version**. An image holds files and tools, but **no kernel**. A container borrows the host's.

That also answers a common confusion: you can run `ubuntu` as a container on an Alpine host. The image only brings Ubuntu's **files and tools** (userland), while the kernel stays the host's.

### Docker Desktop vs Docker Engine

| | Docker Engine | Docker Desktop |
|---|---|---|
| What | The actual Docker service (daemon + CLI) | Engine + GUI + WSL2/VM setup + Compose + extras |
| Used on | **Linux servers** and production | **Windows / macOS developer laptops** |

Production Linux servers need only the Engine. Docker Desktop is a convenience for developers whose OS is not Linux.

### Useful WSL commands

```powershell
wsl --install          # install WSL (admin PowerShell, then restart)
wsl -l -v              # list WSL distros, their state and WSL version
```

---

## 3. The core concepts (the vocabulary)

The big picture first:

```
 Dockerfile ──build──▶ Image ──run──▶ Container
  (recipe)          (frozen package)   (live process)
                       │
                  tag + push
                       ▼
                   Registry ──pull──▶ any other machine
```

### 3.1 Dockerfile

A text file with instructions to build an image. It defines the base environment, dependencies, configuration and the startup command.

**Easy explanation:** a Dockerfile is a **recipe**. Like a recipe lists ingredients and steps, a Dockerfile tells Docker which environment to use (Node, Python), which dependencies to install, which files to include and which command to run when the container starts.

**Problem it solves:** without it, the setup lives in someone's head or in a long wiki page. With it, the environment is **code**: versioned in git, reviewed and repeatable.

### 3.2 Image

A lightweight, standalone, **read-only** package containing the app code, runtime, dependencies, libraries and configuration. It is a template built from a Dockerfile. You can store and share images in registries.

Analogy: the image is the **frozen meal kit**, the container is the **meal being cooked and eaten**.

### 3.3 Container

An isolated **running instance** of an image. You can start many containers from one image, and each gets its own temporary writable layer while running.

Key facts:

- Image = files on disk. Container = a running process.
- When a container is deleted, anything written **inside it** is lost, unless it was stored in a **volume** (see Part 8).

### 3.4 Registry

A service that stores images so anyone with access can pull them. **Docker Hub** (`docker.io`) is Docker's public registry and the default. Others: GitHub Container Registry (`ghcr.io`), Amazon ECR, Azure Container Registry, Google Artifact Registry.

Real registries live in the **cloud** so that servers and CI can reach them. (We ran a local one only to practise.)

### 3.4.1 Repository

One named collection of images inside a registry, usually one app. `library/node` holds Node.js images. A team's `mobywhale/todo-app` would hold theirs.

### 3.4.2 Tag

A name for one image inside a repository, usually a version or variant: `22`, `22-slim`, `1.0`, `latest`. One image can carry several tags.

`latest` is only a **default name**. It does not mean "newest". Docker uses it only when you do not give a tag, so do not rely on it for production.

### 3.4.3 Image name anatomy

```
ghcr.io / yourname / bookeasy-api : 1.0.0
  │          │            │           │
registry   owner     repository      tag
```

| Part | In `docker.io/library/node:22-slim` | If you leave it out |
|---|---|---|
| Registry | `docker.io` | Docker uses Docker Hub |
| Repository | `library/node` | Required |
| Tag | `22-slim` | Docker uses `latest` |

The first part of a repository name is its **namespace** (a Docker Hub user or organization). Docker Official Images live in the special `library` namespace, which you can leave out, so `node:22-slim` and `docker.io/library/node:22-slim` are the same image.

> **The name decides where an image goes: `address/repository:tag`.**

### 3.4.4 Tag vs digest

- A **tag** is a label that can be moved to a different image later.
- A **digest** (`sha256:...`) is the exact fingerprint of one image's content and never changes. Use digests when you need absolute certainty.

### 3.5 Volume

Storage that lives **outside** the container's own filesystem, so your database data survives when the container is deleted. Full details in Part 8.

### 3.6 Network

A virtual network that connects containers so they can talk to each other **by name**. Details in Part 7.

### 3.7 Port mapping

`-p 3000:3000` connects a port on your laptop to a port in the container. Details in Part 7.

### 3.8 Docker Compose

A YAML file that defines **several containers together** so you start your whole system with one command. Details in Part 10.

---

## 4. Dockerfile in depth

### 4.1 The instructions you must know

| Instruction | What it does | When it runs |
|---|---|---|
| `FROM` | Base image to start from (`node:24-slim`) | Build |
| `WORKDIR` | Sets the working folder inside the image (creates it if missing) | Build + run |
| `COPY` | Copies files from your project into the image | Build |
| `RUN` | Runs a command while **building** (install packages, compile) | **Build time** |
| `ENV` | Sets an environment variable that stays in the image | Build + run |
| `ARG` | A build-time-only variable (not available at run time) | Build |
| `EXPOSE` | Documents which port the app uses (does **not** publish it) | Documentation |
| `USER` | Switches to a non-root user | Build + run |
| `HEALTHCHECK` | A command Docker runs to test if the app is healthy | Run time |
| `CMD` | Default command when the container **starts** | **Run time** |
| `ENTRYPOINT` | Fixed executable; `CMD` becomes its default arguments | Run time |

**Rule to remember:** `RUN` = while building the image. `CMD` = when a container starts.

### 4.2 CMD in exec form (important)

```dockerfile
CMD ["node", "dist/server.js"]     # exec form (use this)
CMD node dist/server.js            # shell form (avoid)
```

Exec form makes **Node itself PID 1** in the container. When Docker stops the container it sends **SIGTERM** to PID 1. Node receives it, so your graceful shutdown handler (close the server, `pool.end()`) runs. In shell form, a shell sits in between and may swallow the signal, so Node is killed abruptly.

### 4.3 CMD vs ENTRYPOINT (interview favourite)

- `CMD` is a **default** command. `docker run image other-command` replaces it.
- `ENTRYPOINT` is the **fixed** program. Arguments you pass after the image name are appended to it.
- Common pattern: `ENTRYPOINT ["node"]` plus `CMD ["dist/server.js"]`. For simple apps, just using `CMD` is fine.

### 4.4 ARG vs ENV

| | `ARG` | `ENV` |
|---|---|---|
| Available during build | Yes | Yes |
| Available in the running container | **No** | **Yes** |
| Set with | `--build-arg NAME=value` | `ENV` in Dockerfile, `-e` at run time |

Neither is a safe place for real secrets (see Part 16).

### 4.5 `.dockerignore`

Tells Docker which files **not** to send into the build. It works like `.gitignore`.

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

**Why it matters:**

- **Security:** `.env` must never end up inside an image (anyone who gets the image could read your secrets).
- **Speed and size:** you do not copy your huge local `node_modules` or `.git`.
- **Correctness:** your Windows `node_modules` must not overwrite the Linux ones installed during the build.

### 4.5.1 Instruction order and the cache (why `package.json` is copied first)

```dockerfile
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile     # slow step, cached while the files above are unchanged
COPY . .                               # your source code changes often
```

Docker caches each step. If an earlier step changes, **every step after it is rebuilt**. Source code changes constantly, dependencies rarely. Copying the dependency files first means a code change reuses the cached install and the rebuild takes seconds.

### 4.6 My BookEasy Dockerfile (final, multi-stage), line by line

File: `backend/Dockerfile`

```dockerfile
# ---------- Stage 1: build (the kitchen) ----------
FROM node:24-slim AS build          # start a Node image and call this stage "build"
WORKDIR /app                         # work inside /app
RUN corepack enable                  # enable pnpm (version pinned by packageManager in package.json)

COPY package.json pnpm-lock.yaml ./  # dependency files first, for caching
RUN pnpm install --frozen-lockfile   # install ALL deps (including TypeScript) exactly as locked

COPY . .                             # now copy the source (respecting .dockerignore)
RUN pnpm run build                   # compile TypeScript into dist/

# ---------- Stage 2: runtime (the plate) ----------
FROM node:24-slim AS runtime         # a fresh, clean image
WORKDIR /app
ENV NODE_ENV=production              # production mode for Node and libraries
RUN corepack enable

COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile --prod   # ONLY production dependencies

COPY --from=build /app/dist ./dist   # take just the compiled output from stage 1
COPY migrations ./migrations         # SQL migration files (needed to set up the DB)

USER node                            # do NOT run as root
EXPOSE 4000                          # documentation: the app listens on 4000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD ["node", "-e", "fetch('http://localhost:'+(process.env.PORT||4000)+'/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]

CMD ["node", "dist/server.js"]       # start the compiled server (exec form)
```

Notes:

- The `slim` Node image has **no `curl`**, so the healthcheck uses Node's built-in `fetch`.
- `build` and `start` scripts had to be fixed first: `tsc -p tsconfig.build.json` (with `noEmit: false`, `outDir: dist`) and `node dist/server.js`.

---

## 5. Images, layers and the build cache

### Layers

Every Dockerfile instruction that changes files creates a **layer**. An image is a stack of read-only layers.

```
┌──────────────────────────┐  ← COPY dist           (changes often)
│ layer: compiled app      │
├──────────────────────────┤  ← RUN pnpm install    (changes rarely)
│ layer: node_modules      │
├──────────────────────────┤  ← COPY package.json
│ layer: package files     │
├──────────────────────────┤  ← FROM node:24-slim
│ layer: Node + base OS    │
└──────────────────────────┘
```

Layers are **shared**: two images built from the same base store that base once. That is why images are small on disk and fast to pull.

### Image size lesson from BookEasy

| Image | Size on disk | Compressed | Runs as |
|---|---|---|---|
| Single-stage (first try) | 649 MB | 155 MB | root |
| Multi-stage + prod deps only | 481 MB | 111 MB | `node` |

Smaller image = faster pulls and deploys, plus less to attack.

### Commands

```bash
docker build -t bookeasy-api:1.0 .     # build an image from the Dockerfile in this folder
docker images                          # list images
docker history bookeasy-api:1.0        # show the layers
docker rmi image_name                  # delete an image (name or ID)
```

`-t` names (tags) the image. The final `.` is the **build context**: the folder whose files Docker may copy from. You must run the command in the folder that contains the Dockerfile.

---

## 6. Containers: running and inspecting

### Running

```bash
docker run -d --name todo-2 -p 8080:3000 todo-app
```

| Part | Meaning |
|---|---|
| `-d` | **Detached**: run in the background, terminal stays free |
| `--name todo-2` | Give the container a name (otherwise Docker invents a random one) |
| `-p 8080:3000` | Laptop port 8080 → container port 3000 |
| `todo-app` | The image to run |

### Interactive runs

```bash
docker run --rm -it ubuntu bash
```

| Flag | Meaning |
|---|---|
| `-i` | Keep input open so you can type |
| `-t` | Give you a proper terminal |
| `-it` | Both: an interactive shell inside the container |
| `--rm` | **Auto-delete the container when it stops** (keeps your machine clean) |
| `--name` | Name the container |

Inside, `ps aux` shows only a couple of processes. That shows a container is **one isolated process tree**, not a whole computer.

### Container lifecycle commands

```bash
docker ps                       # running containers
docker ps -a                    # all containers (including stopped)
docker start container_name     # start a stopped container
docker stop container_name      # stop a running container (sends SIGTERM, then SIGKILL)
docker rm container_name        # remove a stopped container
docker logs container_name      # see its output (add -f to follow live)
```

> Containers do **not** auto-start after a laptop or Docker restart (my `db` container showed `Exited 255`). Use `docker start`, or a restart policy (Part 19).

### Looking inside a running container: `docker exec`

```bash
docker exec -it bookeasy-api sh
docker exec -it db psql -U postgres -d bookeasy -c "\dt"
```

- `docker exec` runs a command **inside an already running container**.
- `docker run` creates a **new** container from an image.
- `-c "\dt"` is a psql option: run this one SQL/psql command and exit (`\dt` lists tables).
- `docker compose exec db psql ...` is the Compose version. You use the **service name** (`db`).

### Passing configuration: `-e`

```bash
docker run -e DATABASE_URL=postgres://... -e JWT_ACCESS_SECRET=... image
```

`-e` sets an environment variable inside the container.

- Fine for **throwaway local test values**.
- Not for real secrets (visible in `docker inspect`, shell history, process lists). Production secrets go through platform or CI secrets (Part 16).
- Why set it again if `.env` exists? Because `.env` is blocked from the image by `.dockerignore` (on purpose), so the container has no `.env` file and must receive values from outside.

---

## 7. Networking

### 7.1 `localhost` inside a container means the container itself

If the API container uses `localhost:5432`, it looks for Postgres **inside itself**, finds nothing and fails. Each container has its own `localhost`.

My real error: `getaddrinfo ENOTFOUND db`. The API tried to resolve a host named `db` but there was no shared network and no container with that name.

### 7.2 Two different problems, two different tools

| Problem | Tool |
|---|---|
| Laptop (browser, Postman) → container | **Port mapping** `-p 4000:4000` |
| Container → container | **Custom network** (name = hostname) |

### 7.3 Port mapping `-p HOST:CONTAINER`

```bash
-p 8080:3000     # open http://localhost:8080 on the laptop → reaches port 3000 in the container
```

The app must listen on all interfaces. Express `app.listen(port)` with no host does this, so no code change was needed. (Listening only on `127.0.0.1` inside a container makes it unreachable from outside.)

### 7.4 User-defined networks

```bash
docker network create bookeasy-net
docker run -d --name db --network bookeasy-net -e POSTGRES_PASSWORD=secret -e POSTGRES_DB=bookeasy postgres:17
docker run -d --name bookeasy-api --network bookeasy-net -p 4000:4000 \
  -e DATABASE_URL=postgres://postgres:secret@db:5432/bookeasy \
  -e JWT_ACCESS_SECRET=throwaway-test-value-0123456789abcdef \
  bookeasy-api:1.0
```

On a user-defined network, **the container name is the hostname**. That is why the URL contains `@db`. If your Postgres container is named something else, change that part of the URL.

### 7.5 DATABASE_URL anatomy

```
postgres://  postgres  :  secret  @  db  :  5432  /  bookeasy
 protocol     user        password   host   port    database name
```

### 7.6 Why my "wrong password" still worked

I passed a different password than my local Postgres uses and it still connected. Reason: the API was talking to the **new Postgres container** (`POSTGRES_PASSWORD=secret`), not the Postgres installed on Windows (password `bookeasy123`). Two different databases. Always know **which** database a connection string points to.

### 7.7 Docker's built-in networks

Containers on the **default bridge** network cannot find each other by name. On a **user-defined** network (or a Compose network) they can. This is the main reason to create your own network.

---

## 8. Volumes and data

### The problem

A container's filesystem is **temporary**. Delete the container and the data is gone. A database container that loses its data on every restart is useless.

### The solution: volumes

Storage managed by Docker that lives **outside** the container's filesystem and is **attached to a path inside** the container.

```bash
docker volume create bookeasy-pgdata
docker run -d --name db -v bookeasy-pgdata:/var/lib/postgresql/data postgres:17 ...
```

```
-v  bookeasy-pgdata : /var/lib/postgresql/data
        │                       │
   volume name          folder INSIDE the container
   (on the host side)   where Postgres stores its files
```

Postgres writes to its data directory as usual and does not know a volume exists. The files land in the volume and survive container deletion.

### Three kinds of mounts

| Type | Syntax | Use |
|---|---|---|
| **Named volume** | `-v name:/path` | Database data. Docker manages the location. **Recommended.** |
| **Bind mount** | `-v D:\project:/app` | Share a host folder with the container (live code editing in dev) |
| **Anonymous volume** | `-v /path` | Random hash name, easy to lose track of. Avoid; clean leftovers. |

### Volume commands

```bash
docker volume ls
docker volume inspect bookeasy-pgdata
docker volume rm bookeasy-pgdata        # deletes the data permanently
```

### Rules I must remember

- The **volume** holds the data, not the container. Deleting the container keeps the data.
- You can mount the volume at a **different path** inside the container, but then the app must be told to use that path. For the official Postgres image, `/var/lib/postgresql/data` is where Postgres expects data, so keep it.
- `POSTGRES_PASSWORD` and `POSTGRES_DB` are applied **only the first time**, when the data directory is empty. Changing them later on an existing volume does nothing.
- The postgres image creates the database from `POSTGRES_DB`. You do not create it by hand.
- My local (Windows) Postgres stores data in `C:\Program Files\PostgreSQL\<version>\data`, completely separate from Docker volumes.

---

## 9. Running migrations in Docker

A migration tool is just a **client** that connects to Postgres and sends SQL. The `pgmigrations` table records which migrations already ran.

```bash
docker run --rm --network bookeasy-net \
  -e DATABASE_URL=postgres://postgres:secret@db:5432/bookeasy \
  bookeasy-api:1.0 node_modules/.bin/node-pg-migrate -m migrations --migration-file-language sql up
```

What happens:

1. Docker starts a **temporary** container from the API image (`--rm` deletes it afterwards).
2. It joins the same network, so it can reach `db`.
3. It runs the migration tool, which connects to `db` and creates the tables.
4. The data goes into the `db` container's **volume**, so it persists.
5. The temporary container disappears. The tables stay.

Check:

```bash
docker exec -it db psql -U postgres -d bookeasy -c "\dt"
```

Because the Postgres image was started with a volume, anything migrations create is stored in the volume. `node-pg-migrate` had to be moved from `devDependencies` to `dependencies`, because the production image installs only production dependencies.

---

## 10. Docker Compose

### The problem it solves

Running the full BookEasy system by hand looks like this:

```
docker network create ...
docker volume create ...
docker run -d --name db --network ... -v ... -e ... -e ... postgres:17
docker run -d --name api --network ... -p ... -e ... -e ... --build ...
```

What is wrong with that:

- Very long commands that are **hard to remember** and easy to mistype.
- The order matters (the DB must be ready first), and nothing enforces it.
- Nothing is written down, so the setup lives in your terminal history and a teammate cannot reproduce it.
- Cleanup means remembering every container, network and volume.

### The solution

**Docker Compose** lets you describe the entire stack (API, Postgres, Redis, ...) in **one YAML file** (`compose.yaml`) and start or stop everything with **one command**.

Two things Compose does for you:

1. It **creates a network automatically** and every service joins it, so the service name is the hostname. A service called `db` is reached at `@db`. You never run `docker network create`.
2. It **creates the volumes** you declare.

### The words in a Compose file

| Word | Meaning | Same as this flag |
|---|---|---|
| `services` | The list of containers. Each one is a "service". | each `docker run` |
| `image` | Use a ready-made image (`postgres:17`) | the image name |
| `build` | Build the image from a Dockerfile | `docker build` |
| `ports` | Laptop port : container port | `-p` |
| `environment` | Environment variables | `-e` |
| `volumes` | Attach a volume | `-v` |
| `depends_on` | Start this one after another | new |
| `healthcheck` | A test that tells Docker when a service is really ready | new |
| `profiles` | Only start this service when that profile is requested | new |
| `tmpfs` | A folder kept in RAM, wiped when the container stops | like `--tmpfs` |

**`image` vs `build`:** `image: postgres:17` pulls a ready-made image. `build: .` builds one from the Dockerfile in this folder. That is why the `api` service has no `image:` line. Compose names the image it builds `<project>-<service>` (here `backend-api`).

### My `compose.yaml` (file: `backend/compose.yaml`)

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: secret          # local throwaway value only
      POSTGRES_DB: bookeasy
    volumes:
      - bookeasy-pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d bookeasy"]
      interval: 5s
      timeout: 3s
      retries: 10

  api:
    build: .                              # build from ./Dockerfile
    ports:
      - "4000:4000"
    environment:
      DATABASE_URL: postgres://postgres:secret@db:5432/bookeasy   # "db" = service name
      JWT_ACCESS_SECRET: local-docker-test-secret-0123456789abcdef
    depends_on:
      db:
        condition: service_healthy          # wait until db is really ready

  test-db:                                  # disposable database for tests
    image: postgres:17
    profiles: ["test"]                      # not started by a normal "up"
    environment:
      POSTGRES_PASSWORD: test
      POSTGRES_DB: bookeasy_test
    ports:
      - "5433:5432"                         # 5433 so it does not clash with other Postgres
    tmpfs:
      - /var/lib/postgresql/data            # data in RAM, wiped on stop
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d bookeasy_test"]
      interval: 3s
      timeout: 3s
      retries: 10

volumes:
  bookeasy-pgdata:
    external: true                          # reuse the volume I created before
```

### Why healthcheck + depends_on matters

`depends_on` alone only waits until the DB container has **started**, not until Postgres is **ready to accept connections**. Without a healthcheck, the API can start first and crash with a connection error. `condition: service_healthy` waits for the healthcheck to pass.

### Concepts inside the file

- **Profiles:** `test-db` has `profiles: ["test"]`, so a normal `docker compose up` ignores it. `docker compose --profile test up -d test-db` starts it on demand.
- **`tmpfs`:** the test database lives in RAM, so every restart gives a clean empty DB. That is perfect for tests.
- **`external: true`:** the volume was created outside Compose. Compose must reuse it and not make a new one.
- **Port 5433:5432:** laptop 5433 → container 5432, so it does not clash with a local Postgres on 5432.

### Compose names

- Project name = folder name (`backend`). Containers: `backend-db-1`, `backend-api-1`. Network: `backend_default`.
- Compose automatically reads a `.env` file **for variable substitution** (`${VAR}`), and it requires `#` comments (not `//`). My `//` comments caused `unexpected character "/"`.

### Compose commands

```bash
docker compose up -d --build        # build images if needed, start everything in background
docker compose up -d                # start without rebuilding
docker compose ps                   # status and health
docker compose logs -f api          # follow one service's logs
docker compose exec db psql -U postgres -d bookeasy -c "\dt"   # run a command in the db container
docker compose run --rm api <cmd>   # run a one-off container for a service
docker compose stop                 # stop (keep containers)
docker compose down                 # stop and remove containers and the network (volumes stay)
docker compose down -v              # also remove volumes (DATA LOSS)
docker compose --profile test up -d test-db   # start the test database
```

### Testing against `test-db`

```bash
docker compose --profile test up -d test-db
pnpm test                      # runs on the LAPTOP, connecting to localhost:5433
docker compose --profile test stop test-db
```

- `pnpm test` runs on your laptop (it is not inside a container). The tests connect to the Docker database through the mapped port 5433.
- `.env.test` uses `postgres://postgres:test@localhost:5433/bookeasy_test` and a throwaway JWT secret.
- Vitest's `globalSetup` runs the migrations, so even after the tmpfs database is wiped the schema is rebuilt automatically (my second run applied all 4 migrations from scratch, and all 27 tests passed).

---

## 11. Production-ready images

### 11.1 Multi-stage builds

**Problem:** to build a TypeScript app you need the compiler and dev dependencies, but production does not need them. A single-stage image ships all of it: bigger, slower and with more attack surface.

**Solution:** use two stages.

- Stage 1 (**build**, "the kitchen"): install everything, compile.
- Stage 2 (**runtime**, "the plate"): fresh image, install only production dependencies, copy only the compiled output.

Nothing else from stage 1 reaches the final image. Result: 649 MB → 481 MB, and it only contains `dist`, `migrations`, `node_modules`, `package.json`, `pnpm-lock.yaml`.

### 11.2 Production dependencies only

`pnpm install --prod` skips `devDependencies` (TypeScript, Vitest, tsx, etc.). Anything the running container needs, including the migration tool, must be in `dependencies`.

### 11.3 Non-root user

```dockerfile
USER node
```

By default containers run as **root**. If an attacker breaks into the app, root inside a container is much more dangerous. Running as `node` limits the damage. Check with `docker exec -it <container> whoami` (should print `node`).

### 11.4 Healthcheck

Docker runs the check every 30 s. Statuses: `starting`, `healthy`, `unhealthy`. `docker compose ps` shows it. Orchestrators and Compose use it to know when a service is truly ready, and to restart broken ones.

### 11.5 Graceful shutdown

My `server.ts` handles SIGINT/SIGTERM: it closes the server and `pool.end()`. Combined with exec-form `CMD`, `docker stop` shuts the app down cleanly instead of killing it mid-request.

### 11.6 Production-only app config

- `NODE_ENV=production` is set in the image.
- Required env: `DATABASE_URL`, `JWT_ACCESS_SECRET` (at least 32 characters). Defaults: `PORT` 4000, `DB_SSL` false.
- A production script is needed for admin creation: compiled code runs as `node dist/scripts/create-admin.js`, not `tsx`.

---

## 12. pnpm lockfile and reproducible installs

`pnpm-lock.yaml` records the **exact version and integrity hash of every package** (including sub-dependencies). `package.json` says "^5.0.0" (a range). The lockfile says "exactly 5.0.3, with this hash".

- Without it, `pnpm install` today and in three months could install different versions, and a new bug appears with no code change.
- `pnpm install --frozen-lockfile` is **strict**: it installs exactly what is locked, and fails if `package.json` and the lockfile disagree. That is what CI and Docker builds should use.
- `corepack enable` plus the `"packageManager": "pnpm@x.y.z"` field in `package.json` pins the pnpm version too.
- Always commit the lockfile to git.

---

## 13. Registries: tag, push, pull, login

### The 4 commands

| Command | What it does |
|---|---|
| `docker tag` | Gives an existing image **another name**. Copies nothing. |
| `docker push` | Uploads the image to a registry |
| `docker pull` | Downloads an image |
| `docker login` | Signs in to a registry |

### `docker tag` adds a second name, not a copy

```bash
docker tag backend-api:latest localhost:5000/bookeasy-api:1.0.0
docker images        # two rows, SAME image ID
```

One person with two name tags. No extra disk space. Deleting one name (`docker rmi name`) keeps the image while another name still points to it.

The tag is needed because `docker push` reads the **name** to decide where to send the image. `backend-api:latest` has no registry address, so Docker would assume Docker Hub.

### Local practice registry (learning only)

```bash
docker run -d -p 5000:5000 --name registry registry:2          # start a registry container
docker tag backend-api:latest localhost:5000/bookeasy-api:1.0.0 # give it the registry's name
docker push localhost:5000/bookeasy-api:1.0.0                   # upload
curl.exe http://localhost:5000/v2/_catalog                      # list repositories (PowerShell: curl.exe)
curl.exe http://localhost:5000/v2/bookeasy-api/tags/list        # list tags
docker rmi localhost:5000/bookeasy-api:1.0.0                    # simulate a fresh machine
docker pull localhost:5000/bookeasy-api:1.0.0                   # download it back
docker stop registry ; docker rm registry                       # clean up
```

### Real registries and tokens

A token is **proof of who you are** without sending your password. It works like the JWT in my BookEasy API:

| | BookEasy API | Registry |
|---|---|---|
| Server | Express app | `ghcr.io`, Docker Hub, ECR |
| Who is asking | A user | Me or the CI robot |
| Proof | JWT | Access token |
| Allows | Bookings, admin actions | Push or pull images |

Pushing must be restricted, otherwise a stranger could overwrite my image with a malicious one. Tokens can be **limited** (one repo only) and **thrown away**, so a leak does little damage.

| Registry | Who gives the token |
|---|---|
| `ghcr.io` in GitHub Actions | GitHub, **automatically** (`GITHUB_TOKEN`, valid for one run) |
| Docker Hub | I create an access token in Docker Hub and store it as a CI secret |
| AWS ECR | AWS credentials |

Rules:

- Log in to a registry by typing the credential **myself** in my own terminal (`docker login`), never by pasting it into chat.
- When does an image get pushed? **Every time code that I want to ship changes**, not once. In CI the usual rule is: test on every push, build and push the image only when code lands on `main`, tagged with a version or commit ID.
- Free-tier limits of registries change, so check their pricing pages.

---

## 14. Command cheat sheet

### Images

| Command | Meaning |
|---|---|
| `docker build -t name:tag .` | Build an image from the Dockerfile in this folder |
| `docker images` | List images |
| `docker pull name:tag` | Download an image |
| `docker tag src dst` | Add another name to an image |
| `docker push name:tag` | Upload to a registry |
| `docker rmi name` | Remove an image |
| `docker history name` | Show layers |

### Containers

| Command | Meaning |
|---|---|
| `docker run -d --name n -p 4000:4000 image` | Create and start in the background |
| `docker run --rm -it image sh` | Temporary interactive container |
| `docker ps` / `docker ps -a` | Running / all containers |
| `docker start n` / `docker stop n` | Start / stop |
| `docker rm n` | Remove a container |
| `docker logs -f n` | Follow logs |
| `docker exec -it n sh` | Open a shell in a running container |
| `docker inspect n` | Full details (JSON) |

### `docker run` flags

| Flag | Meaning |
|---|---|
| `-d` | Run in background |
| `-it` | Interactive terminal |
| `--rm` | Delete container when it stops |
| `--name` | Name it |
| `-p HOST:CONTAINER` | Publish a port |
| `-e KEY=value` | Environment variable |
| `-v name:/path` | Mount a volume |
| `--network net` | Join a network |

### Networks and volumes

```bash
docker network create net      docker network ls      docker network rm net
docker volume create vol       docker volume ls       docker volume rm vol
```

### Compose

```bash
docker compose up -d --build   docker compose down      docker compose ps
docker compose logs -f api     docker compose exec db sh    docker compose run --rm api <cmd>
docker compose --profile test up -d test-db
```

### Cleanup (be careful)

```bash
docker system df                 # how much disk Docker uses
docker container prune           # remove all stopped containers
docker image prune               # remove dangling images
docker volume prune              # remove unused volumes (can delete data!)
docker system prune              # remove stopped containers, unused networks, dangling images
```

---

## 15. Troubleshooting (errors I really hit)

| Symptom | Cause | Fix |
|---|---|---|
| Docker Desktop installer says it cannot install / "WSL not installed" | WSL2 missing | Admin PowerShell: `wsl --install`, restart, install Ubuntu |
| `/health` returns 500 with `getaddrinfo ENOTFOUND db` | API cannot resolve host `db` (no shared network or wrong name) | Put both containers on the same user-defined network or use Compose |
| Migration fails with `ENOTFOUND db` | The `db` container is stopped (`Exited 255`) after a restart | `docker start db` (or `docker compose up -d`) |
| Compose: `failed to read .env: unexpected character "/"` | `//` comments in `.env` | Use `#` for comments |
| API unreachable from the browser | Missing `-p`, or app bound to `127.0.0.1` inside the container | Add `-p`; listen on all interfaces |
| `/` or `/favicon.ico` returns 404 | Normal: the API has no such routes | Test `/health` instead |
| `build` script produced nothing, `start` could not find the file | `tsc` ran with `noEmit`, `start` pointed at `.ts` | `tsconfig.build.json` plus `node dist/server.js` |
| Changed `POSTGRES_PASSWORD` but nothing changed | It applies only to an empty data directory | Remove the volume (loses data) or change the password inside Postgres |
| Code change makes the build slow | `COPY . .` placed before the dependency install | Copy `package.json` and the lockfile first |
| Port already in use | Another program uses that host port | Change the left side of `-p` (e.g. `5433:5432`) |
| `curl` in PowerShell behaves strangely | `curl` is an alias for another command | Use `curl.exe` |
| Container exited immediately | The app crashed on start | `docker logs <name>` |

Debug routine: `docker ps -a` → `docker logs <name>` → `docker exec -it <name> sh` → check environment variables and network names.

---

## 16. Secrets and security rules

1. **Never** put secrets (passwords, JWT secrets, API keys) in a Dockerfile, in an image or in git. Anything baked into an image can be read by anyone who gets the image.
2. `.dockerignore` blocks `.env` and `.env.*` from the build context.
3. `-e` on the command line is acceptable **only for throwaway local test values**. Production secrets come from the platform's or CI's secret store.
4. Compose files with real passwords must not be committed. Use throwaway values locally.
5. Run as a non-root user (`USER node`).
6. Use small base images (`slim`, `alpine`) and production-only dependencies.
7. Pin versions (`postgres:17`, `node:24-slim`), avoid bare `latest` in production.
8. **If a secret ever appears in chat, a screenshot or a commit, treat it as exposed:** reset the database password and rotate the JWT secret.
9. Type registry or cloud credentials **yourself** in your own terminal; never paste them to anyone.

---

## 17. How Docker connects to testing, CI/CD and deployment

```
 Code ──▶ Test ──▶ Build image ──▶ Push to registry ──▶ Deploy (pull and run)
  you     CI        Dockerfile        ghcr.io / Hub        server
```

| Stage | Docker's role |
|---|---|
| **Development** | Run Postgres/Redis without installing them. Same stack for the whole team via Compose. |
| **Testing** | A disposable test database (`test-db` with `tmpfs`) gives clean, repeatable tests. In GitHub Actions the same idea is a Postgres **service container**. |
| **CI** | The pipeline builds the Docker image on every change so a broken Dockerfile is caught early. |
| **CD** | The built image is tagged and **pushed to a registry**. |
| **Deployment** | The server **pulls the same image** and runs it. What was tested is exactly what runs in production, because the image is the unit that moves, not loose files. |

Important correction from earlier: in CI, **tests run on the runner with a Postgres service container**, which mirrors my `test-db` setup. Running the tests inside the built image is optional.

---

## 18. Interview questions with short answers

1. **What is Docker?** A platform that packages an app and its dependencies into a container so it runs the same everywhere.
2. **Container vs VM?** A VM has its own OS and kernel (heavy, slow). A container shares the host kernel and is just an isolated process (light, fast).
3. **Image vs container?** An image is the read-only template. A container is a running instance of it.
4. **What is a layer?** One cached, read-only step of the image. Layers are shared between images.
5. **Why copy `package.json` before the source?** So the dependency install layer stays cached when only code changes.
6. **`CMD` vs `RUN`?** `RUN` executes at build time. `CMD` is the default command at container start.
7. **`CMD` vs `ENTRYPOINT`?** `ENTRYPOINT` is the fixed program, `CMD` gives default arguments or the default command you can override.
8. **`ARG` vs `ENV`?** `ARG` exists only during the build. `ENV` also exists in the running container.
9. **What is a multi-stage build?** Build in one stage, copy only the result into a clean final stage, to make the image smaller and safer.
10. **How do containers talk to each other?** Through a user-defined network (or Compose), using container or service names as hostnames.
11. **`localhost` inside a container?** The container itself, not your laptop.
12. **Why volumes?** Container data is temporary, volumes persist outside the container.
13. **Named volume vs bind mount?** Named volumes are managed by Docker (databases). Bind mounts share a host folder (live code in dev).
14. **What does `EXPOSE` do?** Documents the port. It does not publish it. `-p` publishes.
15. **Why Compose?** Describe and start a multi-container system with one file and one command, repeatably.
16. **`depends_on` vs healthcheck?** `depends_on` orders startup. A healthcheck with `condition: service_healthy` waits for real readiness.
17. **Why run as non-root?** Limits the damage if the app is compromised.
18. **Why `--frozen-lockfile`?** Reproducible installs, and the build fails on a mismatch.
19. **What is a registry?** A server that stores and serves images (Docker Hub, ghcr.io, ECR).
20. **Tag vs digest?** A tag is a movable label. A digest is the immutable content fingerprint.
21. **How do you keep secrets out of images?** `.dockerignore`, no secrets in the Dockerfile, inject at runtime from secret stores.
22. **Does a container have its own kernel?** No, it uses the host kernel. On Windows that is the WSL2 Linux kernel.

---

## 19. What I have not covered yet

These do not block CI/CD. Learn them in short sessions later.

| Topic | Why it matters |
|---|---|
| **Restart policies** (`restart: unless-stopped`) | Containers come back after a crash or reboot (my `db` stayed stopped) |
| **Logs and cleanup habits** (`docker logs`, `docker system prune`) | Daily debugging, and disk usage |
| **Dev workflow with live reload** (bind mounts or `docker compose watch`) | Code against containers without rebuilding |
| **Image security**: version pinning, vulnerability scans, BuildKit secrets | Common at larger companies |
| **Kubernetes awareness** | Runs many containers across many servers. Just know what it is for now. |
| **AI-engineer extras** | Postgres with the `pgvector` extension in Compose, an inference or model service as its own container, passing API keys safely |
| Clean-up of my leftovers | Two old anonymous volumes, the unused `bookeasy-net` network |

---

### Quick recall (one line each)

- **Image** = recipe result, frozen. **Container** = running process of an image.
- **Volume** = data that survives. **Network** = containers find each other by name. **`-p`** = laptop to container.
- **Compose** = the whole stack in one file. **Healthcheck** = "is it really ready?".
- **Multi-stage** = build in the kitchen, ship only the plate.
- **Registry** = image storage. **Name** = `registry/owner/repo:tag`. **Token** = proof you may push.
- **CI** builds and tests, **CD** ships the image.
