To install the MMAR platform manually, you can follow the steps below. However, we strongly recommend using the single script [docker installation](https://github.com/MM-AR/mmar-docker-installation), which performs all of these steps for you.

The platform consists of the following components:

| Component | Repository | Technology | Default port |
| --- | --- | --- | --- |
| Database | [mmar-database](https://github.com/MM-AR/mmar-database) | PostgreSQL | 5432 |
| Shared data structures | [mmar-global-data-structure](https://github.com/MM-AR/mmar-global-data-structure) | TypeScript | – |
| API Server | [mmar-server](https://github.com/MM-AR/mmar-server) | Node.js, Express | 8000 |
| Sync Server (real-time collaboration) | [mmar-sync-server](https://github.com/MM-AR/mmar-sync-server) | Node.js, Yjs WebSocket | 8060 |
| Metamodeling Client | [mmar-metamodeling-client](https://github.com/MM-AR/mmar-metamodeling-client) | React, Vite | 8075 |
| Modeling Client | [mmar-modeling-client](https://github.com/MM-AR/mmar-modeling-client) | React, Vite | 8085 |

## 1.1 Install Node Environment

To run the project you must install Node.js (https://nodejs.org/en/) on your machine. The clients are built with Vite, which requires **Node.js 20.19 or newer** (the Docker installation uses Node.js 20). If you have problems during the set up of the project, try to update npm and Node.js to a recent version. Further we recommend VSCode or IntelliJ IDEA for your project.
Students can get a free IntelliJ license (https://www.jetbrains.com/de-de/community/education/#students).

No global packages are required. TypeScript, Vite and all other build tools are installed locally with the dependencies of each project.

Next you must clone all the required repositories from the project site.
- https://github.com/MM-AR/mmar-database
- https://github.com/MM-AR/mmar-global-data-structure
- https://github.com/MM-AR/mmar-server
- https://github.com/MM-AR/mmar-sync-server
- https://github.com/MM-AR/mmar-metamodeling-client
- https://github.com/MM-AR/mmar-modeling-client

```
It is important that all of these cloned projects are on the same level in the file system.
The API server and both clients resolve mmar-global-data-structure from source through the
sibling folder ../mmar-global-data-structure, so they will not build if it is placed elsewhere.
We recommend that you create a parent folder named mmar. In this folder you can then place
all project folders related to the mmar project.
```

```bash
mkdir mmar && cd mmar
git clone https://github.com/MM-AR/mmar-database.git
git clone https://github.com/MM-AR/mmar-global-data-structure.git
git clone https://github.com/MM-AR/mmar-server.git
git clone https://github.com/MM-AR/mmar-sync-server.git
git clone https://github.com/MM-AR/mmar-metamodeling-client.git
git clone https://github.com/MM-AR/mmar-modeling-client.git
```

Your folder structure should then look like this:

```
mmar/
├── mmar-database/
├── mmar-global-data-structure/
├── mmar-server/
├── mmar-sync-server/
├── mmar-metamodeling-client/
└── mmar-modeling-client/
```

Next you must install the project specific node modules. All repositories except `mmar-database` are separate Node.js projects. **Install `mmar-global-data-structure` first**, because the other projects compile against it and need its dependencies (e.g., `class-transformer`) to be on disk.

```bash
cd mmar-global-data-structure && npm install && cd ..
cd mmar-server && npm install && cd ..
cd mmar-sync-server && npm install && cd ..
cd mmar-metamodeling-client && npm install && cd ..
cd mmar-modeling-client && npm install && cd ..
```

Each project should now contain a node_modules folder.
After the initialization of the project folders you can begin to set up your database in the next section.

## 1.2 Set up Database
You have to set up your database for the project. This can be done either locally on your computer, or on a remote server of your choice. The DB system is PostgreSQL (https://www.postgresql.org/about/).

For a local installation download and install PostgreSQL (https://www.postgresql.org/download/). The Docker installation uses PostgreSQL 18, so we recommend the same major version.

Create a user (role) with the name **`api`**. The `init.sql` script assigns ownership of all its tables and functions to a role called `api`, so the script fails if that role does not exist. For an easy local setup we recommend the password "root". Be aware that you must use other credentials if you do not work locally on your machine, to ensure that your system is not vulnerable to attackers. PostgreSQL comes with a standard database management tool pgAdmin (https://www.pgadmin.org/). If you prefer another management tool, we recommend DBeaver (https://dbeaver.io/).

Next, create a new database called `api`, owned by the `api` user. You can name it whatever you want, but make sure you keep the name in mind for the next steps.

```sql
CREATE ROLE api WITH LOGIN SUPERUSER PASSWORD 'root';
CREATE DATABASE api OWNER api;
```

Usually a new database has a schema called "public". If you are not familiar with PostgreSQL schemas have a look at https://www.postgresql.org/docs/current/ddl-schemas.html.

Now we are ready to install the schemas containing the table definitions of our meta-metamodel. Before running the script make sure that the database only contains one schema called "public".
To install the latest version of the tables run the `mmar/mmar-database/init.sql` script on your newly created database, either with `psql`:

```bash
psql -h localhost -p 5432 -U api -d api -v ON_ERROR_STOP=1 -f mmar-database/init.sql
```

or with a database tool, e.g., in DBeaver (https://dbeaver.com/docs/wiki/SQL-Execution/).

This installs all the tables specified in the meta-metamodel in the `public` schema and an audit trail in a `logging` schema. The database is empty except for two standard users (`admin` and `test`), an `administrators` user group that `admin` belongs to, and some metaobjects for the standard datatypes.


## 1.3 Configure and Start API Server

### 1.3.1 Configuration

The API server is configured through a `.env` file in the root of the `mmar-server` repository. Copy the template and adapt it:

```bash
cd mmar-server
cp .env.example .env
```

`.env.example` documents every variable. For a local installation you must at least set the following values:

```
# At least 32 characters, otherwise the server will not start.
# Generate one with: openssl rand -base64 48
JWT_SECRET=<your generated secret>

# Password of the database user created in section 1.2
PGPASSWORD=root

# The template defaults to the Docker service name "database".
# For a manual installation, point it at your own PostgreSQL instance.
PGHOST=localhost
PGPORT=5432
PGUSER=api
PGDATABASE=api

HTTPPORT=8000

# "development" enables verbose logging and allows the auth cookie over plain http.
NODE_ENV=development

# Origins of the two clients, which are allowed to call the API with credentials.
CORS_ORIGINS=http://localhost:8075,http://localhost:8085
```

The most important properties here are:
- `JWT_SECRET`: Secret used to sign the login tokens. **Keep this value, you need the identical value for the sync server in section 1.4.**
- `PGHOST` / `PGPORT`: Where your PostgreSQL database is reachable. <mark>The template uses `database:5432`, which only resolves inside Docker. Set `PGHOST=localhost` (or your DB host) for a manual installation.</mark>
- `PGUSER` / `PGPASSWORD` / `PGDATABASE`: The user, password and database created in section 1.2.
- `CORS_ORIGINS`: Comma separated list of the browser origins of the clients, which are then also allowed to send the auth cookie. If you run the clients on other ports or domains, adapt this list. If it is left empty, any origin may call the API, but requests that carry the cookie are refused.

The server validates this configuration on startup and refuses to start if a mandatory variable is missing or invalid, with an error message naming the variable.

The old `config/DBConfig.json` file is no longer used.

### 1.3.2 Start the Server

In the `mmar/mmar-server` folder run:

```bash
npm run start
```

This generates the JSON schemas and the Swagger documentation, builds `mmar-global-data-structure` and the server into the sibling folder `mmar/dist`, and starts `mmar/dist/mmar-server/index.js`. For development you can use `npm run debug` instead, which runs the server with `ts-node` and restarts it with nodemon on every change.

The server is reachable on http://localhost:8000. You can change the port with `HTTPPORT` in the `.env` file. If you change the port, make sure that you adapt it also in the sync server and client configurations.
To test access, open http://localhost:8000/login.

### Authentication
The API provides an authentication module. If you want to use the browser API UI on the http://yoururl:8000/docs/ page, you have to authenticate first on http://yoururl:8000/login. ([Authentication Wiki](https://github.com/MM-AR/mmar/wiki/Authentication))

The default credentials are user: `admin`, password: `admin`. Make sure that you change them if you expose the environment in a public network.

## 1.4 Configure and Start Sync Server

The sync server provides real-time collaboration in the Modeling Client. It hosts one shared [Yjs](https://yjs.dev/) document per scene instance over a WebSocket connection and checks every connection against the access rights stored in the API server. The Modeling Client works without it, but collaborative editing of models is then not available.

Copy the template and adapt it:

```bash
cd mmar-sync-server
cp .env.example .env
```

```
PORT=8060

# Must be byte-identical to JWT_SECRET in mmar-server/.env
JWT_SECRET=<the same secret as in mmar-server/.env>

# The template defaults to the Docker service name "mmar-server".
# For a manual installation, point it at your API server.
API_URL=http://localhost:8000

# How often (in ms) the access of an open connection is re-checked
ACCESS_REVALIDATE_INTERVAL_MS=15000
```

- `JWT_SECRET`: The sync server verifies the tokens issued by the API server itself, so <mark>this value must be exactly the same as `JWT_SECRET` in `mmar-server/.env`</mark>. The server does not start without it. If the secrets differ, clients are disconnected with close code `4401`.
- `API_URL`: Base URL of the API server, without a trailing slash. <mark>The template uses `http://mmar-server:8000`, which only resolves inside Docker. Set it to `http://localhost:8000` for a manual installation.</mark>

Then build and start the server in the `mmar/mmar-sync-server` folder:

```bash
npm run build
npm run start
```

For development you can use `npm run debug` instead, which restarts the server on every change in `src/`.

The sync server listens on `ws://localhost:8060`. To check that it runs, open http://localhost:8060/healthz, which should answer with `ok`.

## 1.5 Insert Example Data
If you arrive at this point without any errors you can insert some metamodel data into your database. If you do not want example metamodels in your database just skip this step.
In the folder `mmar/mmar-database/example_metamodels/up_to_date` you have multiple .json files for example modeling languages. To insert a modeling language into the database, sign in on http://localhost:8000/login and then open the API page http://localhost:8000/docs/. This will show you a UI with all the available API endpoints. Copy the JSON content from an example metamodel and open the API endpoint called `POST /metamodel/sceneTypes`. Click on `Try it out` and paste the JSON data into the text field. Then hit the `Execute` button. On a successful post, you will get a `201` return code and the whole posted SceneType as response.
```
If you get a "no token provided" message, you forgot to login. -> 'http://yoururl:8000/login' -> default credentials -> user:"admin", password:"admin"
```

Alternatively, you can post all example metamodels at once from the `mmar` folder with `curl`:

```bash
TOKEN=$(curl -s -X POST -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}' \
  http://localhost:8000/login/signin | sed 's/^"//;s/"$//')

for file in mmar-database/example_metamodels/up_to_date/*.json; do
  curl -s -o /dev/null -w "$file: %{http_code}\n" -X POST \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer $TOKEN" \
    -d @"$file" http://localhost:8000/metamodel/sceneTypes
done
```

```
!!! Folders in the video are not up to date anymore. This is a separate repository now. The procedure, however, stays the same.
```
- ["Video" -> Insert Example Data](https://github.com/MM-AR/mmar/blob/d27fdf8e5767fbfafd8223b2ee677d581a0c2e96/screenshots/videos/4.4_Insert_Example_Data.mp4)

In the next steps you will learn how to start the Metamodeling Client and the Modeling Client. For the following tasks make sure that the API Server is running and the Database is set up. Otherwise, you will not be able to use the Metamodeling Client or the Modeling Client.

## 1.6 Start Metamodeling Client

The Metamodeling Client is a React application built with Vite. It is configured through Vite environment variables in `.env` (used by `npm run build` and `npm run start:prod`) and `.env.development` (used by `npm run dev` and `npm run start`) in the root of `mmar-metamodeling-client`. Both files are part of the repository and work for a local installation without changes:

```
VITE_API_URL=http://localhost:8000
PORT=8075
```

- `VITE_API_URL`: URL of the API server **as seen from the browser**. If you serve the API server under a domain, set it to that URL, e.g., `https://api.your-domain.org`.
- `PORT`: Port of the client.

In the `mmar/mmar-metamodeling-client` folder run:

```bash
npm run dev
```

This starts the Vite development server on http://localhost:8075/. Check if you have access to http://localhost:8000/ (API server). Otherwise, the client cannot load the DB content.

If the connection to the API server works, you can sign in with the default credentials (see section "Configure and Start API Server"). As soon as you are signed in you can work with existing metamodels or create new metamodels for the MMAR client.


## 1.7 Start Modeling Client

The Modeling Client is configured in the same way, through `.env` and `.env.development` in the root of `mmar-modeling-client`:

```
VITE_API_URL=http://localhost:8000
VITE_SYNC_URL=ws://localhost:8060
PORT=8085
```

- `VITE_API_URL`: URL of the API server as seen from the browser.
- `VITE_SYNC_URL`: WebSocket URL of the sync server as seen from the browser. Use `wss://` if the sync server is served over https.
- `PORT`: Port of the client.

In the `mmar/mmar-modeling-client` folder run:

```bash
npm run dev
```

This starts the Vite development server on http://localhost:8085/. Check if you have access to http://localhost:8000/ (API server). Otherwise, the client cannot load the DB content. For real-time collaboration, the sync server on port 8060 must be running as well.

The Modeling Client uses a Sign-In form. You find the credential information in the section "Configure and Start API Server". Make sure that you change user credentials if you expose the environment in a public network.
After login you should be able to use the modeling toolkit with the example metamodels loaded in the previous step, or your newly created metamodels.

## 1.8 Production Build

The `npm run dev` commands above are meant for local development. To build and serve an optimized version of a client, run the following command in the client folder:

```bash
npm run start:prod
```

This builds the client into its `dist` folder and serves it with `vite preview` on the configured port. You can also run `npm run build` alone and serve the resulting `dist` folder with any static web server (e.g., nginx).

<mark>Note</mark> that the `VITE_*` variables are embedded into the client during the build. If you change them, you have to build the client again.

As soon as you expose the platform to the internet, you should use a reverse proxy server, e.g., nginx, to redirect secured connections with SSL certificates to your specific ports, i.e., 8000 (API server), 8060 (sync server, WebSocket), 8075 (Metamodeling Client), and 8085 (Modeling Client). In that case also:
- set `VITE_API_URL` and `VITE_SYNC_URL` of the clients to the public `https://` and `wss://` URLs,
- set `CORS_ORIGINS` in `mmar-server/.env` to the public `https://` origins of the two clients,
- set `TRUST_PROXY_HOPS` in `mmar-server/.env` to the number of proxies in front of the API server, and `PUBLIC_BASE_URL` to its public URL,
- set `NODE_ENV=production` in `mmar-server/.env`,
- generate a new `JWT_SECRET` and use it in both `mmar-server/.env` and `mmar-sync-server/.env`.
