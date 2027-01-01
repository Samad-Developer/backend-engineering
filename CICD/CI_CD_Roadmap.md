# 🚀 CI/CD Learning Roadmap

> From your laptop to real users. Follow the stages in order.

**Before you start:** basic Git, a working app (frontend or backend), and the command line.
**Example stack:** GitHub Actions, Node.js, Docker, PostgreSQL. The ideas apply to any stack.

## 🗺️ Learning path

| Stage | Topic | Level |
|:-:|---|---|
| 01 | CI/CD foundations | Basic |
| 02 | Git and GitHub workflow | Basic |
| 03 | Automated testing | Basic |
| 04 | GitHub Actions fundamentals | Basic |
| 05 | Build a real CI pipeline | Core |
| 06 | Environments and secrets | Core |
| 07 | Docker in CI/CD | Core |
| 08 | Database migrations | Core |
| 09 | Continuous deployment | Core |
| 10 | Pipeline security and speed | Production |
| 11 | Reliability and monitoring | Production |
| 12 | Advanced topics | Optional |

---

## Stage 01: CI/CD foundations

1. The manual deployment process and its problems
2. Continuous Integration
3. Continuous Delivery vs Continuous Deployment
4. Pipeline, stage and trigger
5. Code build vs image build vs running a container
6. Artifacts
7. Environments
8. Deployment failure and rollback

✅ **Outcome:** explain how code travels from a laptop to production.

## Stage 02: Git and GitHub workflow

1. Feature branches and the `main` branch
2. Pull requests and code review
3. Merge conflicts
4. Merge strategies: merge, squash, rebase
5. Branch protection and required status checks
6. Repository permissions
7. Tags and releases

✅ **Outcome:** all changes reach `main` through a pull request.

## Stage 03: Automated testing

| Order | Type | Checks | Example tool |
|:-:|---|---|---|
| 1 | Unit | One function or component | Vitest |
| 2 | Integration | Parts working together, including the database | Vitest |
| 3 | API | Endpoints and responses | Supertest |
| 4 | End-to-end | Complete user journeys | Playwright |

- Separate test database
- Clean data for each test
- Test important features first
- Flaky tests: find and fix the cause

✅ **Outcome:** tests run with one command on a clean machine.

## Stage 04: GitHub Actions fundamentals

1. Workflow files in `.github/workflows`
2. YAML basics
3. Events: `push`, `pull_request`, `workflow_dispatch`
4. Jobs, steps and runners
5. `run` commands and `uses` actions
6. `with` and `env`
7. `needs` and `if`
8. `permissions`
9. Logs and debugging a failed run

✅ **Outcome:** write a workflow and explain every line.

## Stage 05: Build a real CI pipeline

1. Check out the code
2. Set up the runtime
3. Install from the lockfile
4. Lint
5. Type check
6. Start service containers, such as PostgreSQL
7. Run unit and integration tests
8. Build the application
9. Run end-to-end tests
10. Require these checks before merging

✅ **Outcome:** broken code cannot be merged.

## Stage 06: Environments and secrets

1. Development, test, staging and production
2. Environment variables vs secrets
3. Public vs private variables (`NEXT_PUBLIC_` is visible in the browser)
4. Build-time vs runtime configuration
5. GitHub secrets, variables and environments
6. Hosting platform variables
7. Secret rotation
8. Least-privilege access

> ⚠️ Never commit passwords, keys or real `.env` files. If one leaks, replace it immediately.

✅ **Outcome:** the same code runs everywhere without hardcoded settings.

## Stage 07: Docker in CI/CD

1. Production Dockerfile and `.dockerignore`
2. Multi-stage builds
3. Non-root user
4. Health check
5. Build the image in CI
6. Smoke test the image
7. Tag with the commit ID
8. Push to a registry, such as GHCR

✅ **Outcome:** every release is a tested image you can identify.

## Stage 08: Database migrations

1. Migration files and history
2. Development vs production commands (Prisma: `migrate dev` vs `migrate deploy`)
3. Testing migrations in CI
4. Backward-compatible changes: add, move data, then remove
5. Handling a failed migration
6. Backups and restore practice
7. Why rolling back code does not roll back data

✅ **Outcome:** change the database without losing data or breaking the app.

## Stage 09: Continuous deployment

1. Managed platforms, such as Vercel and Render
2. Container deployment from a registry
3. Deploy only after checks pass
4. Preview, staging and production deployments
5. Run migrations as one controlled step
6. Automatic triggers and deploy hooks
7. Manual approval for production
8. Health check after deploying
9. Roll back to the previous version

✅ **Outcome:** a merge releases safely, and you can undo it.

## Stage 10: Pipeline security and speed

**Security**
- Dependency scanning
- Secret scanning
- Image scanning
- Trusted actions pinned to a commit ID
- Minimum workflow permissions

**Speed and cost**
- Dependency caching
- Docker layer caching
- Parallel jobs
- `concurrency` to control overlapping runs
- Timeouts

✅ **Outcome:** a pipeline that is safer, faster and predictable.

## Stage 11: Reliability and monitoring

1. Application and deployment logs
2. Error tracking, such as Sentry
3. Uptime checks
4. Performance and database monitoring
5. Alerts
6. Incident response
7. Recovery from backups

✅ **Outcome:** you hear about problems early and know what to do.

## Stage 12: Advanced topics (optional)

- Matrix builds
- Reusable workflows
- Self-hosted runners
- OIDC for cloud access
- Semantic versioning and automated releases
- Blue-green and canary releases
- Infrastructure as Code
- Kubernetes, including readiness and liveness checks

---

## 🔁 The complete pipeline

```text
Laptop
  ↓ push a branch
Pull request
  ↓ lint → type check → test → build
Review and merge into main
  ↓
Build image → smoke test → push to registry
  ↓
Migrate database → deploy → health check
  ↓                              ↓ fails
Real users                   Roll back the app
  ↓
Monitor → fix → back to Laptop
```

## 🎯 Final project checklist

- [ ] Pull requests run all checks automatically
- [ ] `main` is protected
- [ ] No secrets in the repository
- [ ] Images are tagged with the commit ID
- [ ] Migrations run automatically and safely
- [ ] Deployment happens only after checks pass
- [ ] A health check confirms each release
- [ ] You have practised a rollback
- [ ] You have restored a backup
- [ ] Errors and downtime send alerts
