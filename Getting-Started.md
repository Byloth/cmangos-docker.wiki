# Introduction

One of the main goals of the **CMaNGOS Docker** project is **optimization**.  
To achieve this, **two different types** of images have been developed: the one used for **maintainance** (larger) and the one used for **execution**.

With this principle in mind, we can now begin! 🚀

# First time run

First of all, you have to decide up to which client version you want your server to support.  
Both CMaNGOS and CMaNGOS Docker use **three keywords** to identify it; select the one you need and **keep it in mind** for the next steps:

- **`classic`** → World of Warcraft® **v1.12.x**
- **`tbc`** → World of Warcraft: The Burning Crusade® **v2.4.3**
- **`wotlk`** → World of Warcraft: Wrath of the Link King® **v3.3.5a**

## Download the images

Once you've selected the supported client version, you can download the related Docker images.  
To do so, you need to open a shell or command prompt and type the following lines replacing the `<version>` placeholder with the keyword of your choice:

```sh
docker pull ghcr.io/byloth/cmangos/<version>:latest
docker pull ghcr.io/byloth/cmangos/<version>/builder:latest
```

<details>
<summary><strong>e.g.</strong></summary>

For instance, let's say you wish to support up to the `tbc` version of the client...  
What you have to type is:

```sh
docker pull ghcr.io/byloth/cmangos/tbc:latest
docker pull ghcr.io/byloth/cmangos/tbc/builder:latest
```
> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/light-theme/tip.svg">
>   <img alt="Tip" src="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/dark-theme/tip.svg">
> </picture>
>
> Be sure to replace the `<` and `>` characters as well!

</details>

> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/light-theme/info.svg">
>   <img alt="Info" src="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/dark-theme/info.svg">
> </picture>
>
> - The first image downloaded is the `runner`: lighter and aimed at optimizing execution. 
> - The second image is the `builder`: the one to be used during maintenance.

## Configuration

### Create project directory

Create a new directory on your computer to store all the stuff related to your WoW server.  
It's best not to use the same directory as the client: keep them separated from each other.

Download the [`cmangos-docker.zip`](https://github.com/Byloth/cmangos-docker/archive/refs/heads/master.zip)<sup>1</sup> archive, open and extract it inside the newly created directory.

> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/light-theme/tip.svg">
>   <img alt="Tip" src="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/dark-theme/tip.svg">
> </picture>
>
> If you're proficient in using [`git`](https://git-scm.com/), you can directly clone this entire repository instead of downloading it.

Note that the project is _ready-to-use_ and -for this reason- I preferred to choose some _default_ values rather than leaving placeholders in the code.  
For example, I chose to support the `tbc` version of the client since it's my favourite one. 🥰

If you've decided to use another version, open the file named `docker-compose.yml` using a simple text editor (e.g. `notepad.exe`) and be sure to replace all the two occurrences of `tbc` with the correct version of your choice.

> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/light-theme/warning.svg">
>   <img alt="Warning" src="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/dark-theme/warning.svg">
> </picture>
> 
> This procedure doesn't describe a _production-ready_ stack deployment and contains default password values...  
> It's just a simple working example of a basic configuration of CMaNGOS Docker.
>
> If you're looking for more specific guidance, you may find the [Use in Production](use-in-production) page useful.

### Files extraction from the client

Actually, due to legal reasons and copyright policies, CMaNGOS (and -of course- CMaNGOS Docker) cannot be distributed _ready-to-run_ or -at least- not at 100% of its functionality... In fact, it needs **some extra copyrighted files** from Blizzard Entertainment®.  

These files -fortunately- are present within the WoW client: the exact same client you need to play.  
For this reason, if you've purchased and legally own a copy, you can use a CMaNGOS tool to extract these files directly from it.

To do this, we must first identify the path where the WoW client was installed; copy it.  
Then type the following lines replacing both the `<path>` and `<version>` placeholders:

<details>
<summary><strong>Windows Command Prompt</strong> (<code>cmd.exe</code>)</summary>

```bat
docker run --rm ^
           --volume "cmangos_mangosd_data:/home/mangos/data" ^
           --volume "<path>:/home/mangos/wow-client" ^
    ^
    ghcr.io/byloth/cmangos/<version>/builder:latest extract
```
</details>

<details>
<summary><strong>Windows PowerShell</strong> (<code>powershell.exe</code>)</summary>

```powershell
docker run --rm `
           --volume "cmangos_mangosd_data:/home/mangos/data" `
           --volume "<path>:/home/mangos/wow-client" `
    `
    ghcr.io/byloth/cmangos/<version>/builder:latest extract
```
</details>

<details>
<summary><strong>A Unix shell</strong> (e.g. <code>bash</code>)</summary>

```sh
docker run --rm \
           --volume "cmangos_mangosd_data:/home/mangos/data" \
           --volume "<path>:/home/mangos/wow-client" \
    \
    ghcr.io/byloth/cmangos/<version>/builder:latest extract
```
</details>

### Databases initialization

Since it's the first run, it's necessary to create the databases and load the initial data<sup>2</sup> required by CMaNGOS to work correctly.

Open a new shell or a command prompt inside the server project directory you've created earlier and type the following line:

```sh
docker compose --project-name "cmangos" up mariadb
```

Then, within another shell or command prompt, type the following lines (be sure to replace the `<version>` placeholder):

<details>
<summary><strong>Windows Command Prompt</strong> (<code>cmd.exe</code>)</summary>

```bat
docker run --rm ^
           --env MYSQL_SUPERUSER="root" ^
           --env MYSQL_SUPERPASS="root00" ^
           --env MANGOS_DBHOST="mariadb" ^
           --env MANGOS_DBUSER="mangos" ^
           --env MANGOS_DBPASS="mangos00" ^
           --network "cmangos_default" ^
           --volume "cmangos_mangosd_data:/home/mangos/data" ^
    ^
    ghcr.io/byloth/cmangos/<version>/builder:latest init-db
```
</details>

<details>
<summary><strong>Windows PowerShell</strong> (<code>powershell.exe</code>)</summary>

```powershell
docker run --rm `
           --env MYSQL_SUPERUSER="root" `
           --env MYSQL_SUPERPASS="root00" `
           --env MANGOS_DBHOST="mariadb" `
           --env MANGOS_DBUSER="mangos" `
           --env MANGOS_DBPASS="mangos00" `
           --network "cmangos_default" `
           --volume "cmangos_mangosd_data:/home/mangos/data" `
    `
    ghcr.io/byloth/cmangos/<version>/builder:latest init-db
```
</details>

<details>
<summary><strong>A Unix shell</strong> (e.g. <code>bash</code>)</summary>

```sh
docker run --rm \
           --env MYSQL_SUPERUSER="root" \
           --env MYSQL_SUPERPASS="root00" \
           --env MANGOS_DBHOST="mariadb" \
           --env MANGOS_DBUSER="mangos" \
           --env MANGOS_DBPASS="mangos00" \
           --network "cmangos_default" \
           --volume "cmangos_mangosd_data:/home/mangos/data" \
    \
    ghcr.io/byloth/cmangos/<version>/builder:latest init-db
```
</details>

## Running the server

Once you've initialized the database, you're ready to run your personal WoW server for the first time! 🚀

All you've to do is typing the following line:

```sh
docker compose --project-name "cmangos" up
```

### Using the CMaNGOS console

The CMaNGOS server application provides a Command Line Interface on which you can manage users and the server itself.  

> *to be continued...*

---

1. This file may be updated over time.  
Make sure to check it from time to time and follow the [update procedure](install-updates#docker-composeyml-file).
2. This information is about NPCs or mobs that can be found in the game, items or spells that are available or can be cast and quests or events that can be done... In addition, their related stats such as strength, speed or hit points, spawn or drop ratio, experience or gold gained and other stuff like that.  
If you find something that seems wrong or missing while playing, feel free to [report it](https://github.com/cmangos/issues/issues/new/choose) to the CMaNGOS team.