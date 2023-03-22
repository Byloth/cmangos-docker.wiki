# Prerequisites

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/light-theme/info.svg">
  <img alt="Info" src="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/dark-theme/info.svg">
</picture>

All the contents of this guide assume a basic knowledge of your **Operating System**, its **Terminal** and how to use its **Command Line Interface**.  
In fact, these topics won't be covered; however, any other softwares or tools used will be described within the limited scope of their specific implementation.

# Docker

[**Docker**](https://www.docker.com/) is the only software required to run this project properly.

## Installation

To install Docker, visit its [**download page**](https://docs.docker.com/get-docker/) and select your desired operating system.  
The download of the installable executable will start; once done, run it and follow the prompts.

### Does it work?

To check whether the installation was successful, open a shell or command prompt and simply type<sup>1</sup>:

```sh
docker run --rm hello-world
```

You should get text output similar to:

```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
2db29710123e: Pull complete 
Digest: sha256:aa0cc8055b82dc2509bed2e19b275c8f463506616377219d9642221ab53cf9fe
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

# Next steps

- [Getting Started](getting-started)
- [Server Configuration](server-configuration)
- [Database Management](database-management)
- [Install Updates](install-updates)
- [Customization](customization)
- [Use in Production](use-in-production)

---

1. If you're using a Linux-based operating system, you'll probably need to prepend a `sudo` to each `docker` command you run. Due to the way Docker works in a Linux environment, it requires you to run as superuser. <sub>[(read more...)](https://docs.docker.com/engine/install/linux-postinstall/)</sub>