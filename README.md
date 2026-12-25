## 👋 Welcome to xorg 🚀

Debian base image with the Xorg server and X11 tools.

## Image details

- Base image: `debian:bookworm`
- Image: `casjaysdev/xorg:latest`
- Entrypoint: `tini -p SIGTERM -- /usr/local/bin/entrypoint.sh`, stop
  signal `SIGRTMIN+3`
- Healthcheck: `/usr/local/bin/entrypoint.sh healthcheck`
- Ports: none declared
- Packages: `xorg`, `x11-apps`, `tini`, `xserver-xorg`,
  `x11-xserver-utils`, `xinit`, `systemd`, `dbus`, `procps`
  (systemd is installed but is not PID 1)
- No service is started: the image ships no `init.d` scripts
- `pkmgr update|install|remove|clean` wraps `apt-get`

## Install my system scripts

```shell
 sudo bash -c "$(curl -q -LSsf "https://github.com/systemmgr/installer/raw/main/install.sh")"
 sudo systemmgr --config && sudo systemmgr install scripts
```

## Automatic install/update

```shell
dockermgr update os xorg
```

## Install and run container

```shell
mkdir -p "/var/lib/srv/root/docker/casjaysdev/xorg/latest"
git clone "https://github.com/dockermgr/xorg" "$HOME/.local/share/CasjaysDev/dockermgr/xorg"
cp -Rfva "$HOME/.local/share/CasjaysDev/dockermgr/xorg/rootfs/." "/var/lib/srv/root/docker/casjaysdev/xorg/latest/"
docker run -d \
--restart always \
--privileged \
--name casjaysdev-xorg-latest \
--hostname xorg \
-e TZ=${TIMEZONE:-America/New_York} \
-v "/var/lib/srv/root/docker/casjaysdev/xorg/latest/data:/data:z" \
-v "/var/lib/srv/root/docker/casjaysdev/xorg/latest/config:/config:z" \
casjaysdev/xorg:latest
```

## via docker-compose

```yaml
services:
  xorg:
    image: casjaysdev/xorg
    container_name: casjaysdev-xorg-latest
    hostname: xorg
    privileged: true
    environment:
      - TZ=America/New_York
    volumes:
      - "/var/lib/srv/root/docker/casjaysdev/xorg/latest/data:/data:z"
      - "/var/lib/srv/root/docker/casjaysdev/xorg/latest/config:/config:z"
    restart: always
```

## Environment variables

Set them with `docker run -e` or compose `environment`. Files in
`/config/env/*.sh` are read by `entrypoint.sh` and override them.

### Startup

| Variable | Default | Meaning |
|---|---|---|
| `TZ`, `TIMEZONE` | `America/New_York` | time zone |
| `CUSTOM_DNS` | empty | `yes` keeps your `/etc/resolv.conf` |
| `ENV_CONTAINER_NAME` | `xorg` | name used in messages |
| `ENTRYPOINT_MESSAGE` | `yes` | `no` hides startup messages |
| `ENTRYPOINT_STREAM_LOGS` | `no` | `yes` follows `/data/logs/*/*.log` |
| `HEALTH_ENABLED` | `yes` | other values skip the healthcheck |
| `ENV_WEB_SERVER_PORTS` | empty | ports the healthcheck requires |
| `DEBUGGER` | empty | `on` traces the scripts |
| `DEBUGGER_OPTIONS` | empty | extra `set` flags |

The entrypoint writes public DNS servers to `/etc/resolv.conf` unless
`CUSTOM_DNS=yes`. Set the host name with `--hostname`, not `-e HOSTNAME`.

### Service user

| Variable | Default | Meaning |
|---|---|---|
| `SERVICE_USER` | empty | user to create (a name) |
| `SERVICE_GROUP` | the user name | group for that user |
| `SERVICE_UID`, `SERVICE_GID` | `0` | ids for that user |

`PUID` and `PGID` accept a number, used as `SERVICE_UID` and
`SERVICE_GID`, or a name, used as `SERVICE_USER` and `SERVICE_GROUP`.

### For images built on this one

These matter once an image adds `init.d` service scripts.

| Variable | Default | Meaning |
|---|---|---|
| `ENTRYPOINT_STOP_SERVICES` | `no` | `yes` stops services cleanly |
| `ENTRYPOINT_EXIT_ON_SERVICE_EXIT` | `no` | `yes` exits with a service |
| `ENTRYPOINT_STOP_TIMEOUT` | `8` | seconds to wait on stop |
| `EXIT_ON_SERVICE_FAILURE` | `true` | exit on repeated start failures |
| `SERVICE_MONITOR_INTERVAL` | `60` | seconds between checks |
| `SERVICE_FAILURE_THRESHOLD` | `3` | failures that end the container |
| `ENTRYPOINT_STREAM_LOGS` | `no` | `errors` or `all`, see below |

For services added by a derived image, `ENTRYPOINT_STREAM_LOGS=errors`
sends their stderr to the container log, and `all` sends stdout and
stderr.

### Backups

| Variable | Default | Meaning |
|---|---|---|
| `BACKUP_DIR` | `/data/backups` | where `backup` writes |
| `BACKUP_MAX_DAYS` | `7` | days passed to `backup` |
| `BACKUP_RUN_CRON` | empty | hours between backups |
| `BACK_EXCLUDE_DIR` | empty | extra path to leave out |

### Set by the image

`TZ` and `TIMEZONE` (`America/New_York`), `LANG` and `LC_ALL`
(`en_US.UTF-8`), `TERM` (`xterm-256color`), `SHELL` (`/bin/bash`),
`USER` (`root`), `PATH`, `ENV`, `CONTAINER_NAME` (`xorg`), `HOSTNAME`,
`DISTRO_VERSION` (`latest`), `WWW_ROOT_DIR`, `PHP_SERVER`,
`PHP_VERSION`, `NODE_VERSION`, `NODE_MANAGER`, and the empty `PORT` and
`ENV_PORTS`.

## Get source files

```shell
dockermgr download src os xorg
```

## Build container

```shell
git clone "https://github.com/dockersrc/xorg" "$HOME/Projects/github/dockersrc/xorg"
cd "$HOME/Projects/github/dockersrc/xorg" && buildx all
```

## Authors

🤖 casjay: [Github](https://github.com/casjay) 🤖
⛵ casjaysdev: [Github](https://github.com/dockersrc) [Docker](https://hub.docker.com/u/casjaysdev) ⛵
