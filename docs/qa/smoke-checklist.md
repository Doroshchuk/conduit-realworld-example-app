# Smoke checklist

A manual end-to-end check of the local environment: start-up, API, UI, registration and login, database reset, and shutdown. It answers one question: is this environment working and reproducible?

Every check has a stable ID, one step and one expected result, so each row can later become one automated test. Preconditions map to test set-up and clean-up steps map to tear-down.

Setting the environment up is described in [Local setup](../local-setup.md). This page assumes that is done.

## Conventions

- Run every command from the repository root.
- Use three terminals: **A** for the backend, **B** for the frontend, **C** for commands.
- Use one browser window with its developer tools open. In the Network tab, select the `Fetch/XHR` filter and tick the option that keeps the log across page changes.
- `curl -i` prints the status line and headers before the body.
- Times in the database and in Docker logs are in UTC.
- An ID names a check, not its position: a check added later takes the next free number, wherever it sits.

**Test user.** Use throwaway values only, never a real password.

| Field | Value |
|---|---|
| Name | `qa_user_01` |
| Email | `qa_user_01@example.test` |
| Password | A made-up value used nowhere else. Note it down for the login checks. |

## Run record

| Date | Sections | How | Result |
|---|---|---|---|
| 2026-12-16 | 1 to 6 | Manual | All checks matched. SMK-22 was not recorded as run. |
| 2026-12-17 | Targeted checks after the backend address change | Manual | All matched: listener address (SMK-42), direct API access, API access through the frontend, no access through the computer's network address, frontend page, login of an existing user, registration of a new user, unit tests. |
| 2026-12-18 | Targeted checks after the Vite update | Manual | All matched: start-up line (SMK-06), frontend listener on `localhost` only, frontend page, API access through the frontend, hot reload of an edited component, login of an existing user (HTTP 200), registration of a new user (HTTP 201), unit tests. |
| 2026-12-18 | Baseline after the dependency updates: 1 to 4, SMK-38 and SMK-39 | Scripted by an AI assistant: shell commands for the terminal, API and database rows, a browser tool for the UI rows | All matched, including SMK-22, run for the first time. SMK-11 showed the address without `#/` on first load; its expected result was corrected. SMK-15 to SMK-22 used a uniquely named user, removed afterwards. Not run: section 5, because it destroys the database and nothing has changed in the database, its image or the schema since 2026-12-16; SMK-40 and SMK-41, because the database was left running. |

## Preconditions for the whole checklist

| Precondition | How to check | Expected |
|---|---|---|
| The pinned Node.js version is active | `node --version` | `v24.22.3` |
| Docker is running | `docker compose ps` | No `Cannot connect to the Docker daemon` error |
| Ports 3000 and 3001 are free | `lsof -nP -iTCP:3000 -iTCP:3001 -sTCP:LISTEN` | No output |
| Both environment files exist | `ls -l .env backend/.env` | Both files are listed |
| Dependencies are installed | `ls node_modules/.package-lock.json` | The file is listed |
| The browser holds no login for the app | Open `http://localhost:3000` once the app runs | The top bar shows `Login` and `Sign up` |

## 1. Start-up

**Preconditions:** the general ones above.

| ID | Layer | Step | Expected result |
|---|---|---|---|
| SMK-01 | Database | C: `docker compose up --detach --wait` | The last line is `Container conduit-db-1 Healthy` |
| SMK-02 | Database | C: `docker compose ps` | One row for `conduit-db-1`; STATUS `Up … (healthy)`; PORTS `127.0.0.1:5432->5432/tcp` |
| SMK-03 | Database | C: `docker compose exec db pg_isready -U conduit -d conduit_dev` | `/var/run/postgresql:5432 - accepting connections` |
| SMK-04 | Backend | A: `npm run dev -w backend` | `Server running on http://localhost:3001`, then `Connection with development database has been established.` The prompt does not return. |
| SMK-42 | Backend | C: `lsof -nP -iTCP:3001 -sTCP:LISTEN` | One `node` row; the NAME column reads `127.0.0.1:3001 (LISTEN)`, not `*:3001` |
| SMK-05 | Database | C: `docker compose exec db psql -U conduit -d conduit_dev -c '\dt'` | Seven tables: `Articles`, `Comments`, `Favorites`, `Followers`, `TagList`, `Tags`, `Users`; `(7 rows)` |
| SMK-06 | Frontend | B: `npm run dev -w frontend` | `VITE v<version> ready`, where `<version>` is the Vite version recorded in `package-lock.json` (see below), and `Local: http://localhost:3000/`. The prompt does not return. |

**Vite version for SMK-06.** The start-up line must show the version that `package-lock.json` records, whichever that is. Print it in terminal C:

```bash
node -p "require('./package-lock.json').packages['node_modules/vite'].version"
```

**Clean-up:** none. Leave everything running for the next sections.

## 2. API

**Preconditions:** section 1 passed. The expected bodies of SMK-07, SMK-08 and SMK-10 hold while the database has no articles.

| ID | Layer | Step | Expected result |
|---|---|---|---|
| SMK-07 | API | C: `curl -i http://localhost:3001/api/tags` | Status `200`; body `{"tags":[]}` |
| SMK-08 | API | C: `curl -i http://localhost:3001/api/articles` | Status `200`; body `{"articles":[],"articlesCount":0}` |
| SMK-09 | API | C: `curl -i http://localhost:3001/api/user` | Status `401`; body `{"errors":{"body":["You need to login first!"]}}` |
| SMK-10 | API, frontend | C: `curl -i http://localhost:3000/api/tags` | The same answer as SMK-07. This proves the frontend forwards `/api` requests to the backend. |

SMK-07 is the check that proves the chain from the API to the database. SMK-09 makes the backend print an error block in terminal A; that is its normal logging.

**Clean-up:** none.

## 3. UI

**Preconditions:** section 1 passed; the browser holds no login for the app; the database has no articles.

| ID | Layer | Step | Expected result |
|---|---|---|---|
| SMK-11 | UI | Open `http://localhost:3000` | The tab is titled `Conduit`; the address is `http://localhost:3000/`, and gains `#/` once a link in the app has been used; the top bar shows `conduit`, `Home`, `Login` and `Sign up`; the banner reads `A place to share your knowledge.` |
| SMK-12 | UI | Read the home page | Under `Global Feed`: `Articles not available.` Under `Popular Tags`: `Tags list not available` |
| SMK-13 | UI | Click `Login`, then `Sign up` | `/#/login` shows the heading `Sign in` and the fields `Email` and `Password`. `/#/register` shows the heading `Sign up` and the fields `Your Name`, `Email` and `Password`. |
| SMK-14 | UI, API | Reload the home page and read the developer tools | Console: no errors. Network: requests named `articles?limit=3&&offset=0` and `tags`, both with status `200`. |

Use `localhost` in the address, not `127.0.0.1`; the frontend development server answers on `localhost` only.

**Clean-up:** none.

## 4. Registration and login

**Preconditions:** sections 1 to 3 passed; no user with the test email exists; the browser holds no login for the app; the developer tools are open.

Check that the test user does not exist yet. Expected: `0`.

```bash
docker compose exec db psql -U conduit -d conduit_dev -c "SELECT count(*) FROM \"Users\" WHERE email = 'qa_user_01@example.test';"
```

| ID | Layer | Step | Expected result |
|---|---|---|---|
| SMK-15 | UI | Click `Sign up`, enter the test user's name, email and password, and click the `Sign up` button | The address returns to `/#/`. The top bar shows `New Article` and the user name in place of `Login` and `Sign up`. A `Your Feed` tab appears. |
| SMK-16 | API | In the Network tab, open the request named `users` | `POST http://localhost:3000/api/users`; status `201 Created`. Payload: `{"user":{"username":…,"email":…,"password":…}}`. Response: `{"user":{…}}` with `email`, `username`, `bio`, `image` and `token`, and with neither `password` nor `id`. |
| SMK-17 | API | In the Network tab, open the next request named `user` | `GET`; status `200` |
| SMK-18 | Database | C: the "user record" query below | Exactly one record, with the test user's name and email, empty `bio` and `image`, and a `createdAt` of the current time in UTC |
| SMK-19 | Security | C: the "password storage" query below | `hash_prefix` is `$2b$10$` and `length` is `60`. The password is stored as a bcrypt hash, not as the text that was typed. |
| SMK-20 | Authentication | Click the user name in the top bar, then `Logout` | The top bar shows `Login` and `Sign up` again. Under Application, Local Storage, `http://localhost:3000`, the key `loggedUser` is gone. |
| SMK-21 | Authentication | Click `Login`, enter the test user's email and password, and click the `Login` button | The request named `login` is `POST http://localhost:3000/api/users/login` with status `200 OK`. The logged-in top bar is back, and so is the `loggedUser` key. |
| SMK-22 | Authentication | Log out, then log in with the test user's email and a wrong password | The request named `login` has status `422`, the page shows `Wrong email/password combination`, and you stay logged out. |

User record (SMK-18):

```bash
docker compose exec db psql -U conduit -d conduit_dev -x -c "SELECT id, username, email, bio, image, \"createdAt\" FROM \"Users\" WHERE email = 'qa_user_01@example.test';"
```

Password storage (SMK-19):

```bash
docker compose exec db psql -U conduit -d conduit_dev -x -c "SELECT left(password, 7) AS hash_prefix, length(password) FROM \"Users\" WHERE email = 'qa_user_01@example.test';"
```

`-x` prints one field per line. The `id` is `1` for the first user after a reset and higher otherwise; numbers of deleted rows are not reused.

**Clean-up:** skip step 2 if section 5 follows, because the reset needs a user to remove.

1. Log out in the browser: click the user name, then `Logout`.
2. Remove the test user. **Destructive, limited to one row.** Expected: `DELETE 1`.

   ```bash
   docker compose exec db psql -U conduit -d conduit_dev -c "DELETE FROM \"Users\" WHERE email = 'qa_user_01@example.test';"
   ```

   Use this only for a test user that has created no articles or comments. Otherwise use the full reset in section 5.
3. Run the count query from the top of this section again. Expected: `0`.

## 5. Reset and reproducibility

This section destroys the database, rebuilds it, and shows that the application works again.

**Preconditions:** section 4 passed and the test user still exists; the browser is logged out; the backend and frontend are stopped (`Ctrl+C` in terminals B and A).

| ID | Layer | Step | Expected result |
|---|---|---|---|
| SMK-23 | Database | C: `docker compose exec db psql -U conduit -d conduit_dev -c 'SELECT count(*) FROM "Users";'` | `1` or more. This is the evidence of what is about to be lost. |
| SMK-24 | Infrastructure | C: `docker compose down --volumes --dry-run` | Lines starting with `DRY-RUN MODE` that name exactly `Container conduit-db-1`, `Volume conduit_db-data` and `Network conduit_default`. Nothing is changed. |
| SMK-25 | Infrastructure | **Destructive.** C: `docker compose down --volumes` | `Removed` for the same three objects |
| SMK-26 | Infrastructure | C: `docker compose ps -a` | The header line only |
| SMK-27 | Infrastructure | C: `docker volume ls` | `conduit_db-data` is not listed |
| SMK-28 | Infrastructure | C: `docker image ls` | The `postgres` image is still listed |
| SMK-29 | Infrastructure | C: `ls -l .env backend/.env` | Both files still exist |
| SMK-30 | Database | C: `docker compose up --detach --wait` | `Created` for the network and the volume, then `Container conduit-db-1 Healthy`; no download |
| SMK-31 | Database | C: `docker compose logs db` | The log contains `PostgreSQL init process complete; ready for start up.` |
| SMK-32 | Database | C: `docker compose exec db psql -U conduit -d conduit_dev -c '\dt'` | `Did not find any relations.` |
| SMK-33 | Backend, database | A: `npm run dev -w backend`, then repeat SMK-05 | The two start-up lines of SMK-04, then the same seven tables |
| SMK-34 | Database | C: `docker compose exec db psql -U conduit -d conduit_dev -c '\d "Users"'` | Eight columns: `id`, `email`, `username`, `bio`, `image`, `password`, `createdAt`, `updatedAt`. Press `q` if the output ends with `(END)`. |
| SMK-35 | Database | Repeat SMK-23 | `0`. The previous user is gone. |
| SMK-36 | Authentication | B: `npm run dev -w frontend`, then log in with the previous user's email and password | The login is rejected and you stay logged out |
| SMK-37 | UI, API, database, security | Repeat SMK-15 to SMK-19 | The same results, and the `id` in SMK-18 is `1` |

SMK-24 is the scope check before the destructive step: if it names anything else, stop. SMK-26 to SMK-29 are the scope check afterwards: the container and the data are gone, while the image, the environment files and the repository are untouched.

**Clean-up:** the clean-up of section 4.

## 6. Shutdown

**Preconditions:** none.

| ID | Layer | Step | Expected result |
|---|---|---|---|
| SMK-38 | Frontend, backend | Press `Ctrl+C` in terminal B, then in terminal A | Both prompts return |
| SMK-39 | Infrastructure | C: `lsof -nP -iTCP:3000 -iTCP:3001 -sTCP:LISTEN` | No output |
| SMK-40 | Database | C: `docker compose stop` | `Container conduit-db-1 Stopped` |
| SMK-41 | Database | C: `docker compose ps -a` | STATUS `Exited (0)` |

**Clean-up:** none. The data is kept for the next start.

## State after a complete run

| Where | State |
|---|---|
| Database | Stopped. No test user, if the clean-up of section 4 was done after section 5. |
| Browser | Logged out; no `loggedUser` key in Local Storage |
| Ports 3000 and 3001 | Free |
| Repository | No file created or changed by this checklist |

## Notes for automation

- **One row, one test.** Keep the IDs when a check is automated, so manual and automated results can be compared.
- **Layers.** The Layer column says what a test needs: an HTTP client for API rows, a browser for UI rows, a SQL connection for Database and Security rows.
- **Readiness.** Start API and UI tests only after SMK-07 passes. A response from `http://localhost:3001/` is not enough, because that address answers without using the database.
- **Test data.** Either create a uniquely named user per run, or run the clean-up of section 4 before and after.
- **Browser state.** Start every UI test with empty Local Storage for `http://localhost:3000`.
- **Pinned versions.** Read an expected version, such as the one in SMK-06, from `package-lock.json`. Do not hard-code it in the test.
- **Destructive checks.** SMK-25 and the delete in the clean-up change data. Keep them out of any run that must leave the database as it found it.
