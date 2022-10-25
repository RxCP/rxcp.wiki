## Requirements
- Redis
- MySQL
- NodeJs
- PNPM

## Installation
Clone the [repository](https://github.com/RxCP/rxcp)
```sh
$ git clone https://github.com/RxCP/rxcp
```

Install dependencies
```
$ cd rxcp
$ pnpm i
```

## Setup API Server
The next thing we need to do is setup our API server.

At the root of the project cd to `/apps/api`
```
$ cd apps/api
```
Copy `.env.example` to `.env`


### Setup Database
> Create 1 database for your rxcp. This DB will be for the rxcp itself.

> ⚠️ Ragnarok database is required here so If you don't have any you can grab one at `example` folder.

Let's update our value to the correct one. Open `.env` and edit theses variables.
```
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=killmeall
MYSQL_DB_NAME=rxcp

RAGNAROK_HOST=localhost
RAGNAROK_PORT=3306
RAGNAROK_USER=root
RAGNAROK_PASSWORD=killmeall
RAGNAROK_DB_NAME=ragnarok
```



⚠️ more instructions coming soon
