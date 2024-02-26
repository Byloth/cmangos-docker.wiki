# Introduction

One of the main goals of the **CMaNGOS Docker** project is **optimization**.  
To achieve this, **two different types** of images have been developed: the one used for **maintainance** (larger) and the one used for **execution**.

With this principle in mind, we can now begin! 🚀

# First time run

First of all, you have to decide up to which client version you want your server to support.  
Both CMaNGOS and CMaNGOS Docker use **three keywords** to identify it; select the one you need and **keep it in mind** for the next steps:

|                  Game name                 | Game version |  Keyword  |
|--------------------------------------------|--------------|-----------|
|             World of Warcraft®             |  **v1.12.x** | `classic` |
|   World of Warcraft: The Burning Crusade®  |  **v2.4.3**  |   `tbc`   |
| World of Warcraft: Wrath of the Link King® |  **v3.3.5a** |  `wotlk`  |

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
docker run -it --rm ^
           --volume "cmangos_mangosd_data:/home/mangos/data" ^
           --volume "<path>:/home/mangos/wow-client" ^
    ^
    ghcr.io/byloth/cmangos/<version>/builder:latest extract
```
</details>

<details>
<summary><strong>Windows PowerShell</strong> (<code>powershell.exe</code>)</summary>

```powershell
docker run -it --rm `
           --volume "cmangos_mangosd_data:/home/mangos/data" `
           --volume "<path>:/home/mangos/wow-client" `
    `
    ghcr.io/byloth/cmangos/<version>/builder:latest extract
```
</details>

<details>
<summary><strong>A Unix shell</strong> (e.g. <code>bash</code>)</summary>

```sh
docker run -it --rm \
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
docker compose up mariadb
```

From now on, this terminal instance is going to simply print out text indicating that it's working but won't be interactive.  
As long as it prints the text, it will be up and running; once it will be possible to type a command again, it will mean that the execution of the program has stopped.

So, leave it behind and within another shell or command prompt, type the following lines (be sure to replace the `<version>` placeholder):

<details>
<summary><strong>Windows Command Prompt</strong> (<code>cmd.exe</code>)</summary>

```bat
docker run -it --rm ^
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
docker run -it --rm `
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
docker run -it --rm \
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

Once done, go back to the previous terminal (which should still be running) and press the `Ctrl` & `C` keyboard keys at the same time.  
This will cause the program to print some message about it and the execution of the program will stop within a few seconds.

After that, you will be able to type a new command again.

## Running the server

Once you've initialized the database, you're ready to run your personal WoW server for the first time! 🚀

While you still in the server project directory with the terminal, type the following line:

```sh
docker compose up
```

As before: this instance will no longer be interactive and, as long as it prints messages, your own CMaNGOS server will be up and running.

### Using the CMaNGOS console

The CMaNGOS server application provides a Command Line Interface on which you can manage users and the server itself.  
While your CMaNGOS server is still running, you can access it by typing within a new shell of a command prompt the following line:

```sh
docker attach cmangos-mangosd-1
```

Now you can type GMaNGOS commands.

> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/light-theme/warning.svg">
>   <img alt="Warning" src="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/dark-theme/warning.svg">
> </picture>
> 
> Once you're done, **DO NOT** press `Ctrl` & `C` to exit the console.  
> It will cause the program to actually stop running, causing players to be unable to log into the game.
>
> To properly exit the console, press `Ctrl` & `P` followed by `Ctrl` & `Q`.

#### Creating a new account

To create a new account, simply type the following line into the CMaNGOS console, replacing `<username>` and `<password>` respectively:

```sh
account create <username> <password>
```

#### Enabling expansion for an account

Regardless of the actual expansion supported by your CMaNGOS server, you can choose for each individual account which expansion it can benefit from.

Just like what happens on official WoW servers when they release a new expansion: the server does actually support that expansion but you're still not allowed to benefit from what the new expansion introduced until you physically purchase it.  
This setting allows you to implement the same behaviour.

Here's a table describing the various levels of supported expansions:

|                  Game name                 | Game version | Level |
|--------------------------------------------|--------------|-------|
|             World of Warcraft®             |  **v1.12.x** |  `0`  |
|   World of Warcraft: The Burning Crusade®  |  **v2.4.3**  |  `1`  |
| World of Warcraft: Wrath of the Link King® |  **v3.3.5a** |  `2`  |

> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/light-theme/info.svg">
>   <img alt="Info" src="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/dark-theme/info.svg">
> </picture>
>
> Keep in mind that a higher level automatically also includes all of the above.  
> For example, you cannot allow a user to benefit from `wotlk` without benefiting from `tbc`.

To enable (or -of course- disable) a specific level of supported expansion for an account, all you have to do is typing the following command, replacing both `<username>` and `<level>` accordingly:

```sh
account set addon <username> <level>
```

#### Setting GM level for an account

GMs are the Game Masters and -depending on their level- they can perform different actions in the game, such as banning offensive people and teleport stranded players.  

Here a table describing the various GM levels:

|    GM type    | Level |
|---------------|-------|
| Normal Player |  `0`  |
|   Moderator   |  `1`  |
|  Game Master  |  `2`  |
| Administrator |  `3`  |

To change the GM level of a specific account, all you have to do is typing the following command, replacing both `<username>` and `<level>` accordingly:

```sh
account set gmlevel <username> <level>
```

## Stopping the server

To successfully stop the server, you just need to press `Ctrl` & `C` within the terminal where the CMaNGOS server is running; the one where you [previously](#running-the-server) run the server and which should still print some messages.  
This should take a while but will eventually stop gracefully.

# Next steps

- [Server Configuration](server-configuration)
- [Database Management](database-management)
- [Install Updates](install-updates)
- [Customization](customization)
- [Use in Production](use-in-production)

---

1. This file may be updated over time.  
Make sure to check it from time to time and follow the [update procedure](install-updates#docker-composeyml-file).
2. This information is about NPCs or mobs that can be found in the game, items or spells that are available or can be cast and quests or events that can be done... In addition, their related stats such as strength, speed or hit points, spawn or drop ratio, experience or gold gained and other stuff like that.  
If you find something that seems wrong or missing while playing, feel free to [report it](https://github.com/cmangos/issues/issues/new/choose) to the CMaNGOS team.