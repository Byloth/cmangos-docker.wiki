# Update server folder

> [!WARNING]
>
> This page is under construction! ⚠

> [!NOTE]
>
> Do **ALWAYS** a [back-up](database-management#create-a-back-up) before installing updates!

## Updating the working directory

### `docker-compose.yml` file

```ts
/**
 * TBD: Understand what steps are needed to update the working directory...
 */
```

## Downloading updated Docker images

```sh
docker compose pull
```

## Updating the database

From within your project's directory:

```sh
builder/run.sh update-db
```