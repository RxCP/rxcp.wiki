## Requirements
- Redis
- MySQL
- NodeJs
- PNPM

## Installation
Clone the [repository](https://github.com/RxCP/rxcp)
```sh
git clone https://github.com/RxCP/rxcp
```

Install dependencies via **pnpm** (recommended)
```sh
cd rxcp && pnpm i
```

## Setup API Server
The next thing we need to do is setup our API server.

At the root of the project cd to `/apps/api`
```sh
cd apps/api
```
Copy `.env.example` to `.env`


### Setup Database
> Create 1 database for your rxcp. This DB will be for the rxcp itself.

> Don't know how to create a database? Click [here](https://letmegooglethat.com/?q=how+to+create+a+mysql+database)

> ⚠️ Ragnarok database is required, If you don't have one kindly look at the `example` folder.

Update your database credentials in `.env`
```
// /apps/api/.env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=root
MYSQL_DB_NAME=rxcp

RAGNAROK_HOST=localhost
RAGNAROK_PORT=3306
RAGNAROK_USER=root
RAGNAROK_PASSWORD=root
RAGNAROK_DB_NAME=ragnarok
```

After we're done changing the variables It's time to run the migration (Still at the `/apps/api`).
```sh
node ace migration:run
```
Then to add sample data (optional) run:
```sh
node ace db:seed
```
👍 That's It for the API setup.

📝 See Sample Data credentials [here](https://github.com/RxCP/rxcp/wiki/Sample-Data#credentials).

## Setup Admin Web
At the root of the project cd to `/apps/admin` then copy `.env.example` to `.env`

## Running the application
Running on development mode. This will run the `api` and `admin`.

```sh
pnpm dev
```
- API - http://127.0.0.1:3001
- Admin Dashboard - http://127.0.0.1:3000



⚠️ more instructions coming soon
