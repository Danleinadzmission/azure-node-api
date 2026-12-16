# Azure Node API

An Express API that serves country and population data from a MySQL database on Azure, deployed to Azure App Service. Built as part of Mission Ready's Cloud Deployment on Azure project, 2026.

This is the back end. The front end is in [azure-react-client](https://github.com/Danleinadzmission/azure-react-client).

## Features

- `GET /`: all countries
- `GET /oceania`: countries in Oceania
- `GET /country/:countryname`: one country by name
- `GET /population/:continent`: population figures for a continent
- Connects to Azure Database for MySQL over SSL, and deploys automatically to Azure App Service with GitHub Actions on every push to `main`

## Tech stack

- **Back end:** Node.js, Express, mysql2, cors, dotenv
- **Database:** Azure Database for MySQL (the MySQL `world` sample database)
- **Cloud:** Azure App Service, GitHub Actions
- **Tooling:** nodemon

## Getting started

You need Node.js 22 or newer, and an Azure Database for MySQL Flexible Server with your IP address allowed in its firewall.

```bash
git clone https://github.com/Danleinadzmission/azure-node-api.git
cd azure-node-api
npm install
cp .env.example .env
```

Fill in `.env`:

```
MYSQL_HOST=
MYSQL_USER=
MYSQL_PASSWORD=
MYSQL_DATABASE=world
PORT=4000
```

Load `world.sql` into your database once (for example with MySQL Workbench), then start the server:

```bash
npm run dev     # restarts on changes
# or
npm start
```

The API runs on http://localhost:4000.

## Usage

Open http://localhost:4000/oceania in a browser, or point the [React client](https://github.com/Danleinadzmission/azure-react-client) at the API.

![Screenshot of an API response](docs/screenshot.png)
<!-- TODO: add a screenshot at docs/screenshot.png -->

## My role

- Deployed the API to Azure App Service
- Added the GitHub Actions build-and-deploy workflow, signing in to Azure with OpenID Connect

## Credits

Forked from Mission Ready's [node_server_for_azure_mysql](https://github.com/Mission-Ready/node_server_for_azure_mysql) template. The API code comes from that template; I added the Azure deployment setup.
