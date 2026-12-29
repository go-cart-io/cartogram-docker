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

Use a separate checkout for development. Both Compose files use `./data`, so switching between them in the same directory can reuse an incompatible PostgreSQL database.

For the **VS Code Dev Container** workflow, see the [Developer Guide](https://guides.go-cart.io/#/developers/cartogram-web). VS Code forwards port 5173 for Vite.

### CLI Setup (without VS Code)

Start Docker Desktop or Colima with Docker Compose installed. Install [Node.js](https://nodejs.org/) and npm on your Mac or Linux machine. Run the following commands from the root of your development checkout of `cartogram-docker`.

1. Clone the web application and build the frontend manifest that Flask reads at startup. Skip the clone if you already have `cartogram-web` here.

   ```sh
   git clone https://github.com/go-cart-io/cartogram-web.git
   npm --prefix cartogram-web/frontend ci
   npm --prefix cartogram-web/frontend run build-only
   ```

2. Create the development configuration. If you already have a `.env` file, skip this command and set `COMPOSE_FILE=docker-compose-dev.yml` in that file to preserve your other settings.

   ```sh
   sed 's/^COMPOSE_FILE=docker-compose\.yml$/COMPOSE_FILE=docker-compose-dev.yml/' .env.dist > .env
   ```

3. Build and start the services with a local development tag. The source directory mounted at `/root` hides the generator bundled in the image, so download it into the mounted checkout on first use.

   ```sh
   export TAG=:dev
   docker compose up -d --build
   docker compose exec webdev bash /root/tools/pull-executable.sh
   ```

4. Start Flask in the container and Vite on the host. Compose maps Flask to port 5005 and leaves port 5173 free for Vite.

   ```sh
   docker compose exec -d webdev flask run --host=0.0.0.0 --port=5000 --debug
   npm --prefix cartogram-web/frontend run dev -- --host 127.0.0.1 --strictPort
   ```

5. Open [http://127.0.0.1:5005](http://127.0.0.1:5005). Keep Vite running while you edit the application.

### Stopping

Press Ctrl+C to stop Vite, then stop the development services in the same terminal.

```sh
docker compose -f docker-compose-dev.yml down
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

If you are updating from an older version of this repository that used PostgreSQL `12-alpine` to the latest version (`18-alpine`), a direct container restart will fail because PostgreSQL 18 cannot read v12 data files and requires a new volume path structure.

Follow these steps to safely back up your data, update your environment, and restore your database:

1. **Create a Full Database Backup:** Do this while your old v12 container is still running.
   Export all databases, roles, and schemas from your running version 12 container to your host machine:

```bash
docker exec -t cartogram-docker-postgres-1 pg_dumpall -c -U cartogram > postgres12_backup.sql
```

2. **Shut Down the Stack:** Stops all running services.
   Bring down the containers so you can safely reset the local data directory:

```bash
docker compose down
```

3. **Reset the Local Data Directory:** Postgres 18 requires the volume mounted at /var/lib/postgresql.
   Move your old incompatible v12 data folder out of the way and create a clean directory for version 18:

```bash
mv ./data/postgres ./data/postgres_old
mkdir -p ./data/postgres
```

4. **Start the Upgraded Stack:** Docker Compose will spin up postgres:18-alpine with the new volume path.
   Pull the latest code changes (ensuring your `docker-compose.yml` points to `/var/lib/postgresql`) and start your containers:

```bash
git pull
docker compose up -d
```

_(Wait a few seconds for initialization. Run `docker compose logs postgres` to verify it is healthy)._

5. **Restore Your Data:** Populates your tables, users, and schemas into v18.
   Feed your saved SQL backup file back into the new container:

```bash
docker exec -i cartogram-docker-postgres-1 psql -U cartogram < postgres12_backup.sql

```

6. **Clean Up Old Data:** Optional cleanup once verified.
   Once you confirm your application is running correctly and connecting to the database, you can safely delete the backup data:

```bash
rm -rf ./data/postgres_old
rm postgres12_backup.sql
```

**Note on Authentication:** If your web application throws a `password authentication failed` error after restoring, your old v12 role password may have overwritten the new container's password. You can fix this by logging into the database (`docker exec -it cartogram-docker-postgres-1 psql -U cartogram`) and running:

```sql
ALTER USER cartogram WITH PASSWORD 'your_password_from_password_txt';
```
