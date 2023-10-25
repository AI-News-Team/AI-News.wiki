## Overview

Our server runs on a Ubuntu box in the Otago Polytechnic campus. It has `32G` of available storage with `8G` of RAM. This runs the services we need quite well, but further additions—extra or larger models—might may bottlenecks.

## Connection

Obtain login credentials from one of our team and connect to our service via `SSH`. For security reasons we won't document that here.

## Configuration

### Apache2

The web application and API are served by a `Apache2` instance running on our deployment server.

One day, that too will be containerized so our project can be freely transported around.

#### Proxies

Our server limits the available ports, we use couple of proxies for the client application and API. 

Traffic diverted based on its route using a reverse proxy; `/**/*` to the client, and`/api/**/*` to the API.

```apache
# proxy `/api` to API
ProxyPass /api http://localhost:3001
ProxyPassReverse /api http://localhost:3001

# Proxy `/` to client
ProxyPass / http://localhost:3000/
ProxyPassReverse / http://localhost:3000/
```

## Environment

Since some of the modules expect the api to be running on a separate origin, the `virtual.env` must be configured slightly differently.

```shell
VITE_API_HOST=ai-daily-news.op-bit.nz
VITE_API_PORT=
VITE_API_PROXY=true # instruct the front end to prepend api requests with `/api` so the proxy can forward
```

Here, we use `ai-daily-news.op-bit.nz` instead of `localhost` or `api`.

We don't need to provide the port because the default will be `443` (`https`)

We also must set `VITE_API_PROXY=true`. This instructs the frontend to prepend it's api requests with `/api` so the proxy can forward them to the api (see [Proxies](#proxies))

All the other variables are set as described in the [README](https://github.com/AI-News-Team/AI-News#containerized-development)

### Installation

Our server has installed `Docker`, `Docker Compose`, `GNU Make`, and `Apache2`. The containers will install the dependencies needed for each module.

If you've restarted the system, you may need to start the docker daemon again.

```shell
sudo systemctl start docker
```

Or, run `~/.docker-start.sh`.

The `Apache2` daemon should start automatically with the system.

### Deploying

Run `~/clone.sh` to download the repository.

Configured the `virtual.env` as described in the [README](https://github.com/AI-News-Team/AI-News#containerized-development) and followed the necessary adjustments described in [Environment](#Environment).

> #### Advice
> 
> Rather than open multiple SSH sessions, I run our deployment in its own [Screen](https://linuxize.com/post/how-to-use-linux-screen/) so you can still do things while the deployment is live and easily reattach to the session running the services.
> - Get active screens with `screen -ls`
> - Join the running screen session with `screen -r ainews` — where `ainews` is the user defined name of the screen
> - Or, start a new screen session with `screen -S ainews`
> - Exit a screen session with the keyboard shortcut `ctrl+a+d`. Using `exit` or `ctrl+c` will terminate the attached screen and its processes...

Start the deployment with

```shell
make
```

The first time you run this will take some time to build and start everything. The first scrape of news outlets takes some time too, and paraphrasing *300+* articles can take days. Be patient 🙂.

You can stop and start an individual container with somthing like

```shell
docker-compose --env-file virtual.env [up|down|restart] --no-deps [database|scraper|api|client]
```

### Known Issues

#### Search won't start

After a clone. You might get an error like

```plaintext
Starting search ... error

ERROR: for search  Cannot start service search: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: exec: "./init.sh": permission denied: unknown
```

It's the only bash script run during the deployment process with Docker, and cloning files does not include the execute permission. As shown by `ls`

```bash
$ ~/application/search/init.sh -l
-rw-rw-r-- 1 ainews ainews 272 Oct 23 05:24 /home/ainews/application/search/init.sh # notice there is no `x` permission
```

This is easily fixed with

```bash
chmod u+x ~/application/search/init.sh
```

## Maintaining

You can log on to the server at any time and join the screen to see all the logs from all the modules.

### Docker

Use `docker ps` to see what containers are running and their statistics.

You might also want to run `df -h` every now and again to make sure you're not running out of space. Docker eats a lot of space over time, use `docker system df` to see how much space it's using.

Run `docker system prune` every now and again to clear old build caches, dangling images/networks, and stopped containers. This will make images take super long to build again, unfortunately—but necessary from time to time.

## Backups

We don't have automatic backups for the database currently, but you can run backups manually, useful to kickstart the deployments collection of rewritten articles after the service has been rebooted.

Make sure the deployment is running, then detach from any screens and run:

```shell
docker exec -it database /bin/bash
```

This joins the current shell session to the `database` container. just use the `exit` command to disconnect again.

From this attached session you can run the `backup.sh` and `restore.sh` scripts.

Backups go into a `/db/backup` directory in the container, which is mounted (via compose) from the servers local filesystem at `~/application/database/backups`. This means backups are not deleted when the container is destroyed. recloning the repository will, however, so keep them someplace safe if you do that.

Run `./backup.sh` to backup the database, use `restore.sh` to restore from a backup.