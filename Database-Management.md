# Back-ups

> [!WARNING]
>
> This page is under construction! ⚠

First of all, le'ts start the DB (if it isn't running yet):

```sh
docker compose up mariadb -d
```

## Create a back-up

From within your project's directory:

```sh
builder/run.sh backup-db --all > ./cmangos_$(date +"%Y-%m-%d_%H-%M-%S").tar.gz
```
