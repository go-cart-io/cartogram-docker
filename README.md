# cartogram-docker: Docker Application for Web-based Cartogram Generator

Local Docker deployment allows you to run [cartogram-web](https://github.com/go-cart-io/cartogram-web) on your own machine or private server using the provided Docker Compose setup. This is ideal for development, testing, or self-hosted deployments.

For a hassle-free online experience, you can also use the hosted version at https://go-cart.io.

## Prerequisites for Windows Users

1. Install Ubuntu on Windows using [Microsoft's WSL 2 Installation Guide](https://learn.microsoft.com/en-us/windows/wsl/install).

   📌 All subsequent instructions should be run in the Ubuntu WSL environment.

2. Add the following settings to `/etc/wsl.conf`:

   ```
   [automount]
   enabled = true
   mountfstab = true
   root = /mnt/
   options = metadata,uid=1000,gid=1000,umask=0022,fmask=11,case=off
   ```

## Setup Instructions

1. Install Docker and Docker Compose using [Official installation guide](https://docs.docker.com/engine/install/).

   For Linux and Windows wsl users:
   - Add your user to the docker group by using a terminal to run:

   ```shell script
   sudo usermod -aG docker $USER
   ```

   - Sign out and back in again so your changes take effect.

2. Clone repository:

   ```shell script
   git clone https://github.com/go-cart-io/cartogram-docker.git
   cd cartogram-docker
   ```

3. Copy configuration files:

   ```shell script
   cp password.txt.dist password.txt && cp .env.dist .env
   ```

4. Modify `password.txt` and `.env` as needed, leaving `password.txt.dist` and `.env.dist` unchanged.

5. Run the following commands from the root directory of this repository (i.e., the folder containing this readme):

   ```shell script
   export TAG=":latest"
   docker compose pull web
   docker compose up -d
   ```

   The first time you run this command, it may take a while to download and install dependencies. Once everything stats up, you should be able to access the locally-running instance of go-cart.io website at [http://localhost:5001](http://localhost:5001).

   You can also change the TAG to a specific version. For example:

   ```shell script
   export TAG=":1.0.0"
   ```

6. When you would like to permanently stop the go-cart.io local instance, use the command:

   ```shell script
   docker compose down
   ```

## Usage

Please follow instructions on https://guides.go-cart.io/#/tutorials/online, but access your locally-running instance at [http://localhost:5001](http://localhost:5001) instead of https://go-cart.io.

## Development Setup

Use a separate directory **with a different name** for development. Each checkout stores maps and PostgreSQL files under `./data`. [Compose uses the directory name](https://docs.docker.com/compose/how-tos/project-name/) to identify the project by default. Two folders called `cartogram-docker`, even under different parents, can cause Compose to replace the other project's Redis and PostgreSQL containers.

For a new development checkout, run these commands alongside the regular checkout.

```sh
git clone https://github.com/go-cart-io/cartogram-docker.git cartogram-docker-dev
cd cartogram-docker-dev
```

If you already have a separate checkout with the same folder name, you can set `COMPOSE_PROJECT_NAME=cartogram-docker-dev` in its development `.env` instead. Check which project owns your containers before changing names. If you have PostgreSQL 12 data, [read the upgrade instructions](#troubleshooting-upgrading-database-from-v12-to-v18-previous-repo-versions) before updating the checkout or changing the project name.

For the **VS Code Dev Container** workflow, see the [Developer Guide](https://guides.go-cart.io/#/developers/cartogram-web). VS Code forwards port 5173 for Vite.

### CLI Setup (without VS Code)

Start Docker Desktop or Colima with Docker Compose installed. Use [Node.js 24](https://nodejs.org/) with npm on the host. The current frontend dependencies require at least 20.19 on Node 20 or 22.12 on Node 22.

Run the commands below from the development checkout. Use fresh terminals without exported `TAG`, `COMPOSE_FILE` or `COMPOSE_PROJECT_NAME` values. [Shell variables override `.env`](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/). If you exported `TAG` during the regular setup, run `unset TAG` first.

1. Clone the web application and build the frontend manifest that Flask reads at startup. Skip the clone if you already have `cartogram-web` here.

   ```sh
   git clone https://github.com/go-cart-io/cartogram-web.git
   npm --prefix cartogram-web/frontend ci
   npm --prefix cartogram-web/frontend run build-only
   ```

2. For a new checkout, create the development configuration. If `.env` already exists, skip both commands and edit the file to set `COMPOSE_FILE=docker-compose-dev.yml` and `TAG=:dev`. This keeps the development image tag across terminal sessions.

   ```sh
   sed 's/^COMPOSE_FILE=docker-compose\.yml$/COMPOSE_FILE=docker-compose-dev.yml/' .env.dist > .env
   printf '\nTAG=:dev\n' >> .env
   ```

3. Check that `docker compose config --images` lists `gocartio/cartogram-web:dev`. Build and start the services. The source directory mounted at `/root` hides the generator bundled in the image, so download it into the mounted checkout on first use.

   ```sh
   docker compose up -d --build
   docker compose exec webdev bash /root/tools/pull-executable.sh
   ```

4. Start Flask in the foreground so you can see startup errors and tracebacks. Keep this terminal open. Only use this debug setup on a trusted network. The development file publishes Flask, Redis and PostgreSQL on the host.

   ```sh
   docker compose exec webdev flask run --host=0.0.0.0 --port=5000 --debug
   ```

5. In a second terminal, change to the same development checkout and start Vite on the host.

   ```sh
   npm --prefix cartogram-web/frontend run dev -- --host 127.0.0.1 --strictPort
   ```

6. Open [http://127.0.0.1:5005](http://127.0.0.1:5005). Keep both processes running while you edit the application.

### Stopping

Press Ctrl+C in each terminal to stop Flask and Vite. From the development checkout, stop the services.

```sh
docker compose down
```

If you started Colima just for this project, you can now run `colima stop`.

## Server-related Actions

This repository is intended for local Docker deployments.

For server-related actions on go-cart.io, please use the [cartogram-web](https://github.com/go-cart-io/cartogram-web) repository. It contains the deployment workflows and scripts for:

- **Build, publish, and release** a new `gocartio/cartogram-web` image (with optional server update):

  ```shell script
  bash tools/docker-publish.sh
  ```

- **Revert** go-cart.io to a specific released version:

  ```shell script
  bash tools/revert-version.sh <version>
  ```

These scripts trigger the corresponding GitHub Actions in `cartogram-web` (`Build, Publish, Release` and `Revert to a specific version on go-cart.io`).

## Contributing

We welcome and encourage contributions! For details on setting up a development environment and contribution guidelines, please visit our [Developer Guide](https://guides.go-cart.io/#/developers).

## Funding

Development of this software has been supported by the Ministry of Education, Singapore, under its Academic Research Fund Tier 2 (EP2) programme (Award No. MOE-T2EP20221-0007). The views expressed in this repository are those of the authors and do not necessarily reflect the views of the Ministry of Education, Singapore.

## Troubleshooting: Upgrading Database from v12 to v18 (Previous Repo Versions)

These steps upgrade the standard local `cartogram` database, owned by the `cartogram` user. PostgreSQL 18 needs a [different mount point](https://github.com/docker-library/docs/blob/master/postgres/README.md#pgdata) and cannot open a PostgreSQL 12 data directory directly.

Use the original checkout, Compose project name and credentials throughout. Run the commands one at a time and **stop on any error**. The archive below contains only the application database. If you have additional databases, roles or tablespaces, plan a [full cluster backup](https://www.postgresql.org/docs/current/app-pg-dumpall.html) first.

1. Run `docker compose ps -a` and identify the original PostgreSQL 12 container. If it is stopped, use `docker compose start postgres` to restart that existing container. Before proceeding, verify that the mount below points to this checkout's `data/postgres` and that the server reports 12.x.

   ```sh
   docker inspect --format '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}' "$(docker compose ps -q postgres)"
   docker compose exec -T postgres psql -U cartogram -d cartogram -Atc 'SHOW server_version'
   ```

2. Stop writes with `docker compose stop web` for the regular stack or `docker compose stop webdev` for development. Note the map count and export the database to a new, private directory.

   ```sh
   docker compose exec -T postgres psql -U cartogram -d cartogram -c 'SELECT count(*) FROM cartogram_entry;'
   mkdir -m 700 ./data/upgrade-v12
   docker compose exec -T postgres pg_dump -U cartogram -Fc cartogram > ./data/upgrade-v12/cartogram.dump
   docker compose exec -T postgres pg_restore --list < ./data/upgrade-v12/cartogram.dump
   ```

   Check for a `TABLE DATA` entry for `cartogram_entry` in the archive listing. Keep a separate private copy of the dump and the corresponding `./data/userdata` files before continuing. The map files live outside PostgreSQL.

3. Stop the old stack and update the checkout. Check that the selected Compose file now uses `postgres:18-alpine` and mounts `./data/postgres` at `/var/lib/postgresql`. If it still uses version 12, stop here and leave the original directory in place.

   ```sh
   docker compose down
   git pull --ff-only
   docker compose config --images
   ```

4. Move the old directory aside. Start only PostgreSQL so the application cannot create tables before the restore. Confirm the server reports 18.x.

   ```sh
   mv ./data/postgres ./data/upgrade-v12/postgres
   mkdir ./data/postgres
   docker compose up -d --wait postgres
   docker compose exec -T postgres psql -U cartogram -d cartogram -Atc 'SHOW server_version'
   ```

5. Restore into the empty database in [one transaction](https://www.postgresql.org/docs/current/app-pgrestore.html) and compare the map count with step 1.

   ```sh
   docker compose exec -T postgres pg_restore -U cartogram -d cartogram --single-transaction < ./data/upgrade-v12/cartogram.dump
   docker compose exec -T postgres psql -U cartogram -d cartogram -c 'SELECT count(*) FROM cartogram_entry;'
   ```

6. When the counts match, run `docker compose up -d`. For development, restart Flask and Vite as described in [CLI Setup](#cli-setup-without-vs-code). Open a saved map, check its CSV and generate a new map. Retain the original directory and backups until recovery has been verified.
