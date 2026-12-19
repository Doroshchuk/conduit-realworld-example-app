# Local setup

How to bring up this project's local environment from a fresh clone. Every command here was run and checked on 2026-11-25 (macOS, Apple silicon). The database, run, reset, stop and vulnerability-check commands were run again on 2026-12-16. The backend address check under "How access is restricted" was added and run on 2026-12-17. The `npm update` command under "Changing a pinned version" was run on 2026-12-18.

**Covered:** the Node.js runtime, the environment files, the PostgreSQL database, dependency installation, running and stopping the application, running the unit tests and checking known vulnerabilities.
**Not covered:** production mode, seed data and separate test databases. None of them has been verified in this setup.

Where this page and the README differ, this page is authoritative. To check a running environment end to end, follow the [smoke checklist](qa/smoke-checklist.md).

## What is pinned

| Component | Version | Pinned in |
|---|---|---|
| Node.js | 24.22.3 (ships npm 11.19.1) | [`.nvmrc`](../.nvmrc) |
| PostgreSQL | 17.12, by image digest | [`compose.yaml`](../compose.yaml) |
| npm packages | exact versions and integrity hashes | [`package-lock.json`](../package-lock.json) |

## Prerequisites

| Tool | Why | Verified with |
|---|---|---|
| Git | Clone the repository | 2.54 |
| [nvm](https://github.com/nvm-sh/nvm#installing-and-updating) | Installs the exact Node.js version from `.nvmrc` | 0.41.0 |
| [Docker Desktop](https://docs.docker.com/desktop/), or another Docker engine with Compose | Runs PostgreSQL | Engine 29.9.3, Compose 5.7.1 |

Docker must be running before any `docker compose` command. If Docker Desktop is not set to open at login, open it after a reboot and wait until it reports that the engine is running.

Run every command on this page from the repository root. Compose looks for `compose.yaml` and `.env` in the current folder.

## 1. Select the Node.js version

```bash
nvm install
```

With no argument, nvm reads `.nvmrc`, downloads that version if it is missing, and switches to it. In a later terminal session `nvm use` is enough.

Check:

```bash
node --version
```

Expected: `v24.22.3`.

## 2. Create the environment files

Two local files hold settings and secrets. Both are ignored by Git and must never be committed.

| File | Read by | Created from |
|---|---|---|
| `.env` | Docker Compose, to create the database | [`.env.example`](../.env.example) |
| `backend/.env` | The backend, to connect to the database | [`backend/.env.example`](../backend/.env.example) |

Copy the templates:

```bash
cp .env.example .env
```

```bash
cp backend/.env.example backend/.env
```

Generate a database password and a token-signing key. Hex output avoids characters that could break parsing.

```bash
openssl rand -hex 24
```

```bash
openssl rand -hex 32
```

Then edit the two files:

| File | Variable | Value |
|---|---|---|
| `.env` | `POSTGRES_PASSWORD` | the first generated value |
| `backend/.env` | `DEV_DB_PASSWORD` | the same value |
| `backend/.env` | `JWT_KEY` | the second generated value |

The user name (`conduit`) and database name (`conduit_dev`) already match in both templates. If you change them, change them in both files.

Check that Git ignores both files:

```bash
git check-ignore -v .env backend/.env
```

Expected: two lines, each naming the `.gitignore` rule that matches. A file that is not ignored prints nothing.

The rule covers every file whose name starts with `.env`, in any folder, so a later file such as `.env.test` is ignored from the moment it is created. Templates named `.env.example` or `.env.<name>.example` are the exception and stay in Git. Run the same check on any new environment file before its first commit.

## 3. Database

PostgreSQL runs in a container defined in [`compose.yaml`](../compose.yaml). On its first start the image creates the user, password and database from `.env`, so no separate "create database" step is needed.

### Start

```bash
docker compose up --detach --wait
```

`--detach` (short form `-d`) runs it in the background. `--wait` returns only when the health check passes, so the database is accepting connections as soon as the command finishes.

Expected, depending on what already exists:

| Situation | Output |
|---|---|
| First run, or first run after a reset | `Created` for the network and the volume, then `Container conduit-db-1 Healthy` |
| The container exists but is stopped | `Container conduit-db-1 Healthy` |
| The database is already running | `Running`, then `Healthy`; nothing is restarted, so the command is safe to repeat |

The first run also downloads the image: about 166 MB to download, about 700 MB on disk. `docker image ls` lists it as `postgres` with the tag `<none>`, because it is pinned by digest.

The container has no restart policy, so it does not come back by itself. After a reboot, or after Docker restarts, run the start command again.

### Check status

```bash
docker compose ps
```

Expected: one row for `conduit-db-1`, with `Up … (healthy)` in the STATUS column and `127.0.0.1:5432->5432/tcp` in the PORTS column.

A header with no rows means no container is running. It may still exist in a stopped state; add `-a` to list stopped containers too:

```bash
docker compose ps -a
```

### Stop, keeping the data

```bash
docker compose stop
```

Shuts PostgreSQL down and frees port 5432. Expected: `Container conduit-db-1 Stopped`, and `docker compose ps -a` then shows `Exited (0)`, a clean shutdown.

Three commands stop the database. They differ in what they keep:

| Command | Container | Server log | Data |
|---|---|---|---|
| `docker compose stop` | kept, switched off | kept | kept |
| `docker compose down` | removed | removed | kept |
| `docker compose down --volumes` | removed | removed | **deleted** |

The data lives in the Docker volume `conduit_db-data`, not in the container, which is why the first two keep it. After either of them, the start command brings the same data back.

### Reset, deleting all data

> **Destructive.** This permanently deletes every table and row in the local database. There is no undo and no backup.

What the reset removes and what it leaves alone:

| Removed | Kept |
|---|---|
| The container `conduit-db-1` and its log | The PostgreSQL image, so nothing is downloaded again |
| The volume `conduit_db-data`, which holds all data | `.env` and `backend/.env`, including the password |
| The network `conduit_default` | Every file in the repository, and `node_modules` |

`--volumes` removes only the volumes declared in this project's `compose.yaml`, and that file mounts no folder from the host.

**1. Stop the application** (`Ctrl+C` in its terminal) and log out of the app in the browser. A reset does not touch the browser, so a login from the old database would otherwise be left over.

**2. Preview the scope.** This prints what the reset would do and changes nothing:

```bash
docker compose down --volumes --dry-run
```

Expected: lines starting with `DRY-RUN MODE` that name exactly three objects: `Container conduit-db-1`, `Volume conduit_db-data` and `Network conduit_default`. If anything else is named, you are in the wrong folder; stop here.

**3. Reset:**

```bash
docker compose down --volumes
```

Expected: `Removed` for the same three objects.

**4. Check the scope.** `docker compose ps -a` prints only its header, and the volume is gone from this list:

```bash
docker volume ls
```

**5. Start again:**

```bash
docker compose up --detach --wait
```

The result is an empty database with no tables, freshly created from the values in `.env`. Two checks confirm that it was built from scratch:

```bash
docker compose logs db
```

Expected: the log contains `PostgreSQL init process complete; ready for start up.` An ordinary restart says `Skipping initialization` instead.

```bash
docker compose exec db psql -U conduit -d conduit_dev -c '\dt'
```

Expected: `Did not find any relations.`

**6. Start the application again** (step 5). The backend creates its tables only when it starts. If it was left running across a reset, every data request fails with `relation "..." does not exist` until it is restarted.

### Inspect

Server log:

```bash
docker compose logs db
```

SQL prompt inside the container (type `\q` to leave):

```bash
docker compose exec db psql -U conduit -d conduit_dev
```

A single SQL command, without opening a prompt:

```bash
docker compose exec db psql -U conduit -d conduit_dev -c '\dt'
```

Table and column names that contain capital letters need double quotes, for example `'SELECT count(*) FROM "Users";'`. Output longer than the terminal opens in a pager and ends with `(END)`; press `q` to return to the prompt.

## 4. Install dependencies

```bash
npm ci
```

`npm ci` installs exactly what `package-lock.json` records, for the root project and both workspaces (`backend`, `frontend`). It never rewrites the lockfile, and it fails if the lockfile and a `package.json` disagree. Use it in place of `npm install`.

Expected: `added 324 packages`. Two notices are also expected and need no action:

| Notice | Meaning |
|---|---|
| `4 packages have install scripts not yet covered by allowScripts` | `@swc/core`, `bcrypt`, `esbuild` and `fsevents` run a script at install time. With npm 11.19.1 the scripts still run and npm only warns. |
| A number of `vulnerabilities` | Known advisories against the pinned package versions. The number depends on the day, not on this repository: see [Check known vulnerabilities](#check-known-vulnerabilities). They are left as they are by default, so the application under test stays fixed; fixing one is a deliberate change, described in [Changing a pinned version](#changing-a-pinned-version). Do not run `npm audit fix`; it rewrites the lockfile. |

## 5. Run the application

The database must be running (step 3).

```bash
npm run dev
```

This starts two processes in one terminal and keeps running until you press `Ctrl+C`:

| Process | Address | What it does |
|---|---|---|
| Backend (`Node`) | `http://localhost:3001` | The API. Restarts when backend files change. |
| Frontend (`Vite`) | `http://localhost:3000` | Serves the web app and forwards `/api` requests to the backend. |

On every start the backend creates or updates its tables in the database. Wait for both of these lines:

```text
[Node] Server running on http://localhost:3001
[Node] Connection with development database has been established.
```

Do not run the README's `npm run sqlz -- db:create` or any `db:migrate` command. The container already created the database, and the migrations in this repository do not match the schema the application uses.

### Alternative: one terminal per process

`npm run dev` only launches the following two commands side by side. Running them yourself, each in its own terminal, gives each process its own log and lets you restart one without the other.

```bash
npm run dev -w backend
```

```bash
npm run dev -w frontend
```

`-w` names the workspace whose `dev` script to run, and runs it from that workspace's folder, which is how the backend finds `backend/.env`. The backend prints the same two lines as above, without the `[Node]` prefix. Expected from the frontend: `VITE v7.3.5 ready` and `Local: http://localhost:3000/`.

### Check

In a second terminal, the API directly:

```bash
curl http://localhost:3001/api/tags
```

The API through the frontend:

```bash
curl http://localhost:3000/api/tags
```

Expected from both on an empty database: `{"tags":[]}`.

Then open `http://localhost:3000` in a browser. On an empty database the home page shows "Articles not available." and "Tags list not available".

A reply from `http://localhost:3001/` alone does not prove the database is connected; that address answers without touching it. Use `/api/tags`. The bare address `http://localhost:3001/api` returns 404, because every endpoint lives below it.

## 6. Run the unit tests

The unit tests need neither the database nor the running application.

```bash
npm test -- --run
```

Expected: `Test Files  3 passed (3)` and `Tests  12 passed (12)`, exit code 0.

`-- --run` makes the test runner (Vitest) execute once and exit. Plain `npm test` in an interactive terminal stays open in watch mode and re-runs tests when files change; press `q` to leave it.

## 7. Stop everything

Stop the parts in the reverse order of starting them. Each depends on the next, so stopping the database first would make the backend log connection errors.

1. Frontend and backend: press `Ctrl+C` in the terminal running `npm run dev`, or in each terminal if you started them separately (frontend first).
2. Confirm that both ports are free:

   ```bash
   lsof -nP -iTCP:3000 -iTCP:3001 -sTCP:LISTEN
   ```

   Expected: no output. A line of output names a program that is still listening.
3. Database:

   ```bash
   docker compose stop
   ```

   Expected: `Container conduit-db-1 Stopped`. The data is kept (see step 3).

To start again later: open Docker if it is closed, then repeat the start commands from steps 3 and 5. In a new terminal, run `nvm use` first.

## How access is restricted

- **Database:** the port is published as `127.0.0.1:5432`, so only programs on this computer can reach it. Connections through that port must authenticate with the password (SCRAM-SHA-256). Commands run inside the container, such as the `psql` line above, are trusted without a password; that is the image's default and is not reachable from outside the container.
- **Frontend:** the development server listens on `localhost` only.
- **Backend:** the API listens on `127.0.0.1` only, so only programs on this computer can reach port 3001. The web app is not affected: the browser talks to the frontend, which passes `/api` requests on from this computer. To use another address, set `HOST` in `backend/.env`; `HOST=0.0.0.0` opens the API to every device on the same network. To check, run `lsof -nP -iTCP:3001 -sTCP:LISTEN`: the NAME column should read `127.0.0.1:3001 (LISTEN)`.

## Check known vulnerabilities

```bash
npm audit
```

Compares the installed package versions with the public advisory database and prints a report. It needs network access and changes no files. It exits with code 1 whenever it finds something, which is expected here.

```bash
npm audit --omit=dev
```

Limits the report to the packages the running application uses, leaving out development and test tools.

The result belongs to the day it was run. Advisories are published, revised and withdrawn all the time, so the counts can go up or down between two runs even though `package-lock.json` has not changed. For that reason this page states no number. Record each run, with its date, in the [audit log](npm-audit-log.md), and compare runs there.

Do not run `npm audit fix`. It rewrites the lockfile and changes the application under test. Updating a package is a deliberate change: see [Changing a pinned version](#changing-a-pinned-version).

## Known risks, deferred

This is a local sandbox with made-up data, so the risks below are accepted for now and not fixed. Each has a condition for looking at it again.

| Risk | Why it is deferred | Look again when |
|---|---|---|
| `npm audit` still reports findings; the [audit log](npm-audit-log.md) has the counts. On 2026-12-18, 22 of the 29 had a fix inside the declared version ranges. | Taking them all changes several dozen packages of the application under test in one step. They were judged not reachable while both servers listen on this computer only. That is an assessment, not a test. | Automated smoke tests exist that can catch a regression from a large update |
| The other 7 findings, in `sequelize`, `sequelize-cli` and packages below them, have no fix inside the declared ranges. | The only offer is `npm audit fix --force`, which would downgrade both packages. Never run it. | A compatible fixed release is published |
| Nothing scans commits for secrets. | There is no CI yet. The ignore rule and the `git check-ignore` step in section 2 are the only protection. | CI is set up |
| Output of test tools, such as stored browser logins and reports, is not ignored by Git. | No test tool is installed, and it is not decided whether the tests will live in this repository. | A test tool is added here |
| Opening either server to the network, with `HOST=0.0.0.0` or Vite's `--host`, exposes it to every device on that network. | Testing on a real device will need it. | Every time: use a trusted network only, and undo it afterwards |

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `required variable POSTGRES_PASSWORD is missing a value` | `.env` is missing, or the command was run outside the repository root | Create `.env` (step 2) and run from the root |
| `Cannot connect to the Docker daemon` | Docker is not running | Start Docker Desktop and wait until it reports the engine is running |
| `port is already allocated` or `address already in use` on 5432 | Another PostgreSQL is using the port | Find it with `lsof -nP -iTCP:5432 -sTCP:LISTEN` and stop it. The port cannot be changed here because the backend has no port setting |
| `password authentication failed` after editing `.env` | The image applies `.env` only on the first start, while the volume is empty | Restore the old password, or run the destructive reset |
| API answers 500 with `relation "..." does not exist` | The database was reset while the backend kept running | Stop `npm run dev` with `Ctrl+C` and start it again |
| Backend log says it runs on a port other than 3001, and the web app cannot load data | A `PORT` variable is already set in the shell; it takes priority over `backend/.env` | Run `unset PORT`, then `npm run dev` |
| `http://127.0.0.1:3000` refuses the connection | The frontend development server listens on `localhost` only | Use `http://localhost:3000` |
| `http://localhost:3001` refuses the connection although the backend was started | `HOST` in `backend/.env` holds an address this computer cannot listen on, or a `HOST` variable is exported in the shell; that one takes priority over `backend/.env` | Run `lsof -nP -iTCP:3001 -sTCP:LISTEN`; it should show `127.0.0.1:3001`. Remove `HOST` from `backend/.env`, or run `unset HOST`, then start the backend again |
| A login from before a reset is still shown in the browser | A reset does not clear the browser's stored login | Click the user name and `Logout`, or clear the site's local storage |
| `psql` output ends with `(END)` and the prompt does not return | Long output opens in a pager | Press `q` |
| `Could not read package.json` when running an `npm` command | The command was run outside the repository | Change to the repository root |

## Changing a pinned version

- **Node.js:** edit `.nvmrc`, then run `nvm install`.
- **PostgreSQL:** change both the tag and the digest in `compose.yaml`. Print the digest for a tag with:

  ```bash
  docker buildx imagetools inspect postgres:17.12-trixie
  ```

  Use the `Digest` line near the top of the output. Moving to a new major version requires the destructive reset, because data files are not compatible across major versions.
- **npm packages:** two approaches are supported. Which one fits depends on whether the version you want is inside the range that `package.json` already declares.
  - **`npm install`, to add a package or to raise a declared version.** Name the exact version, for example `npm install --save-dev jsdom@31.0.1`. This changes `package.json` and `package-lock.json`.
  - **`npm update`, to move to a newer version that the declared range already allows.** For example `npm update vite --package-lock-only`. This changes only `package-lock.json`, and `node_modules` keeps the old version until `npm ci` has run. The command can also move packages that the named one depends on, so read every changed entry in the diff, not only the one you named.

  With either approach: stop the application first, review the diff, confirm with a clean `npm ci`, and commit every changed file.
