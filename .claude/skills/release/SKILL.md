---
name: release
description: Release a new Monthwise version from the latest main to UAT (monthwise-uat) and, after the user has checked UAT and says go, the same image to production (monthwise). Use when the user asks to build, release or deploy a new version.
---

# Release to UAT, then production

The user's UAT and production installs run in Docker on the user's Mac, so this runs there (a
Remote Control session in `~/DEV/source`). How a release is built is in `README.md`, "Building a
release"; the Docker install and update are in the user manual, chapter "Installing Monthwise".

Production is never touched before the user has checked UAT and said go in their own words.

## Checklist

1. **Check `main`.** `git fetch origin && git switch main && git pull --rebase`. Note the commit,
   that CI is green on it, and what changed since the version now running: the pull requests and
   any new database migrations
   (`git diff --stat <running commit> HEAD -- backend/src/Monthwise.Infrastructure/Persistence/Migrations`).
   Look for new settings or secrets the release needs (for example `Setup__Code` came with login).
2. **Pick the version.** Read the version each install reports (`/api/health`, or Settings).
   Releases so far are 1.1.0 to 1.4.0: bump the minor version when `main` has a `feat`, the patch
   version when it has only fixes. Tell the user the version you picked.
3. **Build** the release image from that commit, the same Dockerfile CI uses:
   ```bash
   docker build --build-arg VERSION=<version> --build-arg COMMIT=$(git rev-parse --short HEAD) -t monthwise:<version> .
   ```
   No git tag is pushed unless the user asks for one (a tag starts the GitHub release workflow).
4. **UAT** (`monthwise-uat`, http://monthwise-uat.localhost, settings in
   `~/Library/Application Support/Monthwise/docker-uat/`):
   - back up the database to `~/Library/Application Support/Monthwise/backups/` before anything
     else;
   - add any new secret the release needs in the install's `secrets/` folder (private to the user,
     never printed in the thread);
   - keep the old settings as `compose.env.bak-<old version>`, point `MONTHWISE_IMAGE` in
     `compose.env` to `monthwise:<version>` and restart with Docker Compose;
   - check: `deploy/smoke-test.sh http://monthwise-uat.localhost` passes, `/api/health` reports
     the new version, the migrations applied, and the logs show no new errors.
5. **Ask the user to check UAT.** Reply with the version and commit, what is new for them to try,
   new migrations, and how to read any new secret (a `cat` of the file, never the value). Stop
   until the user says go for production.
6. **Production** (`monthwise`, http://monthwise.localhost, settings in
   `~/Library/Application Support/Monthwise/docker/`): the same steps as UAT with the **same
   image**. A new secret gets its own value, never UAT's.
7. **Report:** production version and commit, the smoke checks, where the backup and the
   `compose.env.bak-<old version>` are for a rollback.

## Rules

- UAT and production data are the user's real data: never copy, export or show it, and never use
  it for tests or screenshots.
- Stop and tell the user if a backup, a migration or a smoke check fails; do not go on to the next
  step or to production.
- Changes to the repository found during a release (a broken script, a missing doc) go on their own
  `fix/` or `docs/` branch with the normal workflow, never into the release.
