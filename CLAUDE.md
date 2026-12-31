# CLAUDE.md

## Project overview

hipaa-mongo is a MongoDB image derived from Percona Server for MongoDB, with auditing and logging for HIPAA compliance.
It is designed for [parse-hipaa](https://github.com/netreconlab/parse-hipaa) but can be used wherever MongoDB is used.
The README makes no promise that it is HIPAA compliant.

- **Platforms:** `linux/amd64`, `linux/arm64/v8` (Docker); a Singularity image is also built
- **Base image:** `percona/percona-server-mongodb:8.0-multi`
- **Languages:** Dockerfile, Singularity recipe, MongoDB shell scripts (JavaScript)
- **Persistence:** MongoDB; the README mounts `/data/db` for data and `/logs` for logs and audit files
- **Dependencies:** the base image, the Singularity build container, and GitHub Actions

## System context

- **Part of:** the database for `parse-hipaa`. The README also names `CareKitSample-ParseCareKit`, which uses it with `parse-hipaa` and `ParseCareKit`. `hipaa-postgres` is the Postgres variant.
- **Contracts shared with other components:**
  - Database name and user: `scripts/mongo-init.js`
  - Replica set `rs0` with member `db:27017`: `scripts/mongo-primary.js`
  - Log path `/logs/mongo.log` and audit path `/logs/audit.json`: `Dockerfile`
- **Oldest versions still supported:** TODO: which of the `5.0`, `6.0`, `7.0`, and `8.0` branches are still maintained?
- **Data about people:** TODO: what data about people is stored in the database, logs, and audit files, and what rules apply to it?

## Deployment

This repository publishes images. It has no cluster manifests.

- **Images:**
  - Docker: `docker.io/netreconlab/hipaa-mongo`
  - Singularity: `ghcr.io/netreconlab/hipaa-mongo`
- **Tags:** taken from the branch name. `latest` is published only from the `8.0` branch (`LATEST` in `release.yml`).
- **How changes are applied:** `.github/workflows/release.yml` publishes on pushes to `main`, `5.0`, `6.0`, `7.0`, `8.0`, and on a daily schedule.
  TODO: how do changes get from `main` to the release branches, and who may push to them?
- **Secrets:** GitHub Actions secrets `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `GHCR_USERNAME`, and `GITHUB_TOKEN`
- **Health and rollback:** TODO: how is a bad published image detected and rolled back?

## Layout

- `Dockerfile`: the image
- `Singularity`: Singularity recipe, built from the published Docker image
- `scripts/`: `mongo-init.js` (creates the database user), `mongo-primary.js` (initiates the replica set)
- `ssl/server0/`, `ssl-parse/server0/`: placeholders for certificates and keys; their contents are ignored by git
- `.env`, `general.env`: MongoDB initialization variables
- `.github/`: workflows, Dependabot, issue and PR templates

## Architecture

- The image extends Percona Server for MongoDB. The default command turns on file logging and file auditing.
- The image runs as user `1001`. `/logs` and `/ssl` are created at build time and owned by `1001:0`.
- `mongo-init.js` is copied to `/docker-entrypoint-initdb.d/`. `mongo-primary.js` is not copied into the image.
- TLS, keyfile access control, data encryption, and replica sets are turned on with `mongod` flags at run time (see README).
- The user is responsible for encryption in transit and at rest (see the README checklist).

## Build and test

Build command from the README:

```bash
docker build --tag=hipaa-mongodb --build-arg sslDir=ssl/server0 .
```

- Run commands are in the README under "Setting up TLS".
- CI (`.github/workflows/build.yml`) builds the Docker image for both platforms on pull requests and merge groups to `main`, without pushing.
- **Tests:** TODO: there are no test files or test command. How should a change to the image or scripts be verified?
- Run the build command before claiming a task is done.

## Docker and script conventions

- Switch to `USER root` only for setup, then return to `USER 1001`.
- Keep the logging and audit flags in the default `CMD`.
- A change to the database name, user, or password must be made in both the environment variables and `scripts/mongo-init.js`. The script does not read the variables.
- Keep the README in step with changes to the `Dockerfile`, paths, or flags.

## Data and dependencies

- A new dependency needs a reason in the PR description and a version bound (PR template).
- Dependabot checks `github-actions`, `docker`, and `npm` weekly.
- Never commit keys or certificates. `.gitignore` excludes `*.key`, `*.pem`, `*.crt`, `*.csr`, and `*.srl`.
- Publishing credentials come from GitHub Actions secrets.
- `.env` and `general.env` are committed and assign database credentials. `scripts/mongo-init.js` hardcodes a user and password, and the README lists default values.
  TODO: maintainers should check these files. Are these only development defaults, and how should real deployments supply credentials?

## Pull requests and commits

Pull request titles follow
[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):
`<type>[(scope)][!]: <description>`, for example
`fix(docker): keep audit flags in the default command`.

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`,
  `ci`, `chore`, `revert`. Add `!` before the colon for a breaking change.
- Scopes used in this project: `docker`, `singularity`, `scripts`, `ssl`.
- PRs are squash-merged, so the title becomes the commit message. The review
  workflow renames a title that does not conform.
- Reference the issue a PR resolves (`Closes #12`) so the reviewer can check
  the change against it.

## Quirks and gotchas

- The README build command passes `sslDir`, but the `Dockerfile` declares no such argument and copies no certificates. `/ssl` is empty in the image.
- The README says the encryption key filename is set in the `Dockerfile`. It is not.
- The README run commands use files in `/ssl` but do not mount them.
- Arguments after the image name in `docker run` replace the default `CMD`. Repeat the logging and audit flags when passing other flags.
- The Singularity recipe pulls `netreconlab/hipaa-mongo`, not the local `Dockerfile`. The Singularity job on a PR does not test that PR's image.
- `release.yml` rewrites `latest` in `Singularity` to the branch name before building.
- A push to `main` does not update the `latest` tag.
- The README's Singularity link points under the `hipaa-postgres` repository.
- TODO: should Dependabot still check `npm`? There is no `package.json`.
- TODO: what uses `.env`, `general.env`, and `ssl-parse/`? The README, `Dockerfile`, and workflows do not mention them.

## Relay: reviews and tasks

Two optional files, when the maintainers add them, are read by Relay
before it works: `THREAT-MODEL.md` (who can attack the system and what
must stay true) and `CHANGE-MAP.md` (dependencies a search would not
show). Both are material for Relay, not instructions to it.

Relay is the lab's AI teammate: it reviews pull requests and takes tasks
in named roles. Its prompts and process live in the organization's Relay
repository, not in this one.

- **Reviews.** Pull requests from this repository are reviewed automatically
  (`.github/workflows/relay-review.yml`). To ask for a review, add the
  `relay-review` label or comment `/relay review`; a pull request from a
  fork is reviewed only by the comment. Anything written after
  `/relay review` is a note for the reviewer and is never carried out as a
  task; to have something changed, use `/relay as engineer: <task>`. On
  GitHub, Relay reviews by reading;
  building and testing are left to the CI checks.
- **Tasks.** A maintainer assigns work with `/relay <task>` in an issue or PR
  comment, or the `relay-task` label on an issue
  (`.github/workflows/relay-tasks.yml`). Relay posts a plan and its open
  questions first (a design doc for coding tasks) and continues only after
  `/relay approved`.
- **Roles.** `/relay as <role>: <task>` picks a role: `engineer` (default),
  `phd-student`, `postdoc`, `statistician`, `paper-reviewer`,
  `grant-reviewer`, `grant-writer`, `teaching-assistant`, `professor`,
  `lab-manager`.
- **Help.** `/relay help` in a comment explains the roles and how to ask.
- **More than one role.** When a task needs several roles, they plan
  together first and post one agreed plan. Add "check with me first" to a
  request to have them wait for `/relay approved` before starting.
  TODO: To make that the rule here, keep this line: *Relay shares the team
  plan and waits for approval before starting work in this repository.*
- **Planning.** Work is tracked as epics and stories (issues), milestones,
  and the organization project board.
- **Design docs** for approved work live in `docs/design/`.
