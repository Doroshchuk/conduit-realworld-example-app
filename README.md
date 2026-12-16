# ![RealWorld Example App](logo.png)

> **React / Vite + SWC / Express.js / Sequelize / PostgreSQL codebase containing real world examples (CRUD, auth, advanced patterns, etc) that adheres to the [RealWorld](https://realworld.io/) spec and API.**

This codebase was created to demonstrate a fully fledged fullstack application built with **React / Vite + SWC / Express.js / Sequelize / PostgreSQL** including CRUD operations, authentication, routing, pagination, and more.

**[Demo app](https://conduit-realworld-example-app.fly.dev/)&nbsp;&nbsp;|&nbsp;&nbsp;[With Create React App](https://github.com/TonyMckes/conduit-realworld-example-app/tree/create-react-app)&nbsp;&nbsp;|&nbsp;&nbsp;[Other RealWorld Example Apps](https://codebase.show/projects/realworld?category=fullstack)**

> For more information on how to this works with other frontends/backends, head over to the [RealWorld](https://github.com/gothinkster/realworld) repo.

---

## Getting Started

These instructions set up the project on your local machine for development and testing. The full walkthrough, with expected output and troubleshooting, is in [docs/local-setup.md](docs/local-setup.md).

### Prerequisites

Before you run the project, make sure that you have the following tools installed on your computer:

- Text editor/IDE (e.g., VS Code)
- [Git](https://git-scm.com/downloads)
- [nvm](https://github.com/nvm-sh/nvm#installing-and-updating), to install the Node.js version pinned in [`.nvmrc`](.nvmrc) (`24.22.3`, which ships npm `11.19.1`)
- [Docker Desktop](https://docs.docker.com/desktop/) or another Docker engine with Compose, to run PostgreSQL `17.12` from [`compose.yaml`](compose.yaml)

### Installation

1. Clone the repository to your local machine and navigate to the project directory.

   ```bash
   git clone https://github.com/Doroshchuk/conduit-realworld-example-app.git
   cd conduit-realworld-example-app
   ```

2. Install and select the pinned Node.js version.

   ```bash
   nvm install
   ```

3. Install project dependencies exactly as recorded in `package-lock.json`.

   ```bash
   npm ci
   ```

   > :information_source: Use `npm ci`, not `npm install`. It never rewrites the lockfile, so every machine gets the same packages.

### Configuration

1. Create the two environment files from their templates. Both are ignored by Git.

   ```bash
   cp .env.example .env
   cp backend/.env.example backend/.env
   ```

2. Set `POSTGRES_PASSWORD` in `.env`, and the same value as `DEV_DB_PASSWORD` in `backend/.env`. Set `JWT_KEY` in `backend/.env`. See [Create the environment files](docs/local-setup.md#2-create-the-environment-files) for how to generate the values.

3. Start the database. The container creates the user and the database on its first start.

   ```bash
   docker compose up --detach --wait
   ```

### Usage

#### Development Server

To run the project, follow these steps:

1. Start the development server by executing the command:

   ```bash
   npm run dev
   ```

   The backend creates its database tables each time it starts.

2. Open a web browser and navigate to:
   - Home page should be available at [`http://localhost:3000/`](http://localhost:3000).
   - API endpoints should be available below `http://localhost:3001/api/`, for example [`http://localhost:3001/api/tags`](http://localhost:3001/api/tags). The bare `/api` address returns 404.

#### Database

| Action | Command |
| --- | --- |
| Start | `docker compose up --detach --wait` |
| Stop, keeping the data | `docker compose down` |
| Reset, **deleting all data** | `docker compose down --volumes`, then start again and restart the development server |

#### Running Tests

To run the unit tests once, run the following command:

```bash
npm test -- --run
```

Without `-- --run`, `npm test` stays open in watch mode and re-runs the tests when files change.

#### Production

The following command will build the production version of the app:

```bash
npm run start
```

> :warning: Production mode has not been verified in this fork's local setup.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [RealWorld](https://realworld.io/)
- [RealWorld (GitHub)](https://github.com/gothinkster/realworld)
- [CodebaseShow](https://codebase.show/)
- [How to write a Good readme](https://bulldogjob.com/news/449-how-to-write-a-good-readme-for-your-github-project)
