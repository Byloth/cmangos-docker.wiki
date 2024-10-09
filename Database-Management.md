# Back-ups

> [!WARNING]
>
> This page is under construction! ⚠

First of all, le'ts start the DB (if it isn't running yet):

```sh
docker compose up mariadb -d
```

## Creating a back-up

From within your project's directory:

```sh
builder/run.sh backup-db --all > path/to/cmangos_$(date +"%Y-%m-%d_%H-%M-%S").tar.gz
```

## Restoring a back-up

From within your project's directory:

```sh
builder/run.sh restore-db < path/to/cmangos-backup.tar.gz
```

# Querying databases

To execute queries and -more generally- perform various operations on the databases, CMaNGOS Docker provides you both the graphical interface offered by **[phpMyAdmin](https://www.phpmyadmin.net/)** and the CLI `mysql` command within the `builder` Docker container.  
Choose the one that best suits your needs.

## Use phpMyAdmin

phpMyAdmin is included in CMaNGOS Docker but is disabled by default.  
To run it, you need to start it manually or specify the `debug` profile while typing the `docker compose` command.

<details open>
<summary><strong>If you want to start it manually:</strong></summary>

```sh
docker compose up phpmyadmin
```

</details>

<details>
<summary><strong>If you want to specify the <code>debug</code> profile:</strong></summary>

```sh
docker compose --profile debug up
```

</details>

In either case, after running one of these commands, you'll be able to visit the page [`http://localhost:8080`](http://localhost:8080) and perform various operations on the databases with a rather intuitive graphical interface.

## Use the `builder` Docker container

<details open>
<summary><strong>A Unix shell</strong> (e.g. <code>bash</code>)</summary>

Don't forget to replace the `<database>` placeholder with the name of the database you want to query.

```sh
# If you want to execute a single inline query

./builder/run.sh mysql -u root -p <database> -e "SELECT * FROM [...];"
```

```sh
# If you need to execute an entire `.sql` file

./builder/run.sh mysql -u root -p <database> < path/to/queries.sql
```
</details>

<details>
<summary><strong>Windows Command Prompt</strong> (<code>cmd.exe</code>)</summary>

Don't forget to replace the `<version>` placeholder with the correct version of the client you want to support and the `<database>` placeholder with the name of the database you want to query.

```bat
REM If you want to execute a single inline query

docker run -it --rm ^
           --network "cmangos_default" ^
    ^
    ghcr.io/byloth/cmangos/<version>/builder:latest mysql -u root -p <database> -e "SELECT * FROM [...];"
```

```bat
REM If you need to execute an entire `.sql` file

docker run -it --rm ^
           --network "cmangos_default" ^
    ^
    ghcr.io/byloth/cmangos/<version>/builder:latest mysql -u root -p <database> < path/to/queries.sql
```
</details>

<details>
<summary><strong>Windows PowerShell</strong> (<code>powershell.exe</code>)</summary>

Don't forget to replace the `<version>` placeholder with the correct version of the client you want to support and the `<database>` placeholder with the name of the database you want to query.

```powershell
# If you want to execute a single inline query

docker run -it --rm `
           --network "cmangos_default" `
    `
    ghcr.io/byloth/cmangos/<version>/builder:latest mysql -u root -p <database> -e "SELECT * FROM [...];"
```

```powershell
# If you need to execute an entire `.sql` file

docker run -it --rm `
           --network "cmangos_default" `
    `
    ghcr.io/byloth/cmangos/<version>/builder:latest mysql -u root -p <database> < path/to/queries.sql
```
</details>
