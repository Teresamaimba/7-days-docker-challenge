# Day 1: Introduction to Docker

## Overview

Today I started learning Docker and how it works. The main goal was to understand what Docker is, why developers use it, how images and containers work, and how to run my first containers.

I also practised using Docker commands in PowerShell and explored an Ubuntu environment inside a container.

---

## Task 1: Research Docker

### 1. What is Docker?

Docker is a platform used to package applications together with their dependencies into containers.

It helps solve the problem of an application working on my laptop but failing on another computer because of differences in the environment.

Docker packages the application and the components it needs to run, making it easier to move and run applications consistently across different environments.

A Dockerfile acts like a recipe. It contains instructions used to build a Docker image.

### 2. What problem does Docker solve?

Docker solves the problem of applications behaving differently across computers because of differences in software versions, dependencies and configurations.

For example, if an application requires Python 3.12, Docker can package that version together with the required libraries into an image.

When another developer runs the application in a container, it uses the packaged environment instead of depending on the Python version installed directly on their computer.

This makes applications more portable and consistent across different environments.

### 3. What is the difference between an image and a container?

A Docker image is a template used to create containers, while a container is an instance created from that image.

I understood this using a food analogy:

- Dockerfile: The recipe with instructions.
- Image: The prepared food in the sufuria.
- Container: The food served on a plate.

The image is the template, while the container is where the application actually runs.

### 4. Why do developers prefer containerization over virtualization?

Developers often prefer containerization because containers are lightweight and use fewer system resources compared to virtual machines.

Virtual machines run on a hypervisor, and each VM has its own guest operating system.

Containers, on the other hand, share the host operating system kernel instead of running a separate operating system for every application.

This makes containers faster to start and more efficient in resource usage.

### 5. Where are Docker images stored?

Docker images are stored in Docker registries.

Docker Hub is a popular public registry where developers upload, store and share images.

When an image is not available locally, Docker can pull it from a registry such as Docker Hub.

---

## Task 2: Prepare my machine

I installed Docker Desktop on my Windows laptop and configured it to use the Linux engine.

I also checked that Docker was installed and that the Docker CLI could communicate with the Docker Engine.

---

## Task 3: Check whether Docker is running

I used the following commands:

```powershell
docker --version
docker version
```

The first command displayed the installed Docker version. The second displayed both the Docker Client and Server information.

This confirmed that Docker was installed and that the Docker CLI was communicating successfully with the Docker daemon.

### What is the Docker daemon?

The Docker daemon is the background service responsible for managing Docker objects such as images, containers, networks and storage.

I understood the process as:

1. I enter a Docker command in the terminal.
2. The Docker Client sends the request to the Docker daemon.
3. The daemon performs the requested operation.
4. The result is returned to the terminal.

### Screenshot: Docker installation and version

![Docker version](screenshots/01-docker-version.png)

---

## Task 4: Run my first containers

### 1. Run the Hello World container

I ran:

```powershell
docker run hello-world
```

Docker did not already have the `hello-world` image on my computer. The Docker daemon pulled it from Docker Hub, created a container from the image and ran it.

The container displayed the message:

**Hello from Docker!**

This confirmed that my Docker installation was working correctly.

### Screenshot: Running my first container

![Hello World](screenshots/02-hello-world.png)

### 2. Run an Ubuntu container

Next, I ran:

```powershell
docker run -it ubuntu bash
```

Docker did not have the Ubuntu image locally, so it downloaded the image from Docker Hub.

The command started an interactive Ubuntu container and opened a Bash shell.

Once inside the container, I ran:

```bash
cat /etc/os-release
```

This command displayed information about the operating system. The output showed Ubuntu 26.04.1 LTS.

I then ran:

```bash
whoami
```

The output was:

```text
root
```

This showed that I was logged in as the root user inside the container.

I used:

```bash
exit
```

to leave the Ubuntu container and return to PowerShell.

### What did I learn from this exercise?

I learned that Docker can run an Ubuntu environment inside a container without me having to install Ubuntu directly on my Windows laptop or create a virtual machine.

---

## Task 5: Investigate images and containers

After running the containers, I checked which images were available locally.

### 1. List Docker images

I ran:

```powershell
docker images
```

I could see two images:

- `hello-world:latest`
- `ubuntu:latest`

These were the images Docker had pulled from Docker Hub.

I also learned that `latest` is a tag commonly used as the default when no other tag is specified.

### 2. List all containers

I ran:

```powershell
docker ps -a
```

This displayed three containers:

- One Ubuntu container.
- Two Hello World containers.

The containers had an `Exited (0)` status. This meant they had stopped successfully.

The Ubuntu container stopped when I typed `exit`, while the Hello World containers stopped after completing their short programs.

### 3. Check running containers

I ran:

```powershell
docker ps
```

The output showed no running containers.

This helped me understand the difference between:

- `docker ps`: Displays running containers.
- `docker ps -a`: Displays all containers, including stopped ones.

At this point, I had two images, three stopped containers and zero running containers.

### Screenshot: Exploring Ubuntu and inspecting containers

![Ubuntu and containers](screenshots/03-ubuntu-containers.png)

---

## Task 6: Clean up containers and images

The final task was to clean up the containers and images created during the exercises.

First, I removed the three containers individually:

```powershell
docker rm boring_hodgkin
docker rm cranky_davinci
docker rm keen_gould
```

I then checked:

```powershell
docker ps -a
```

The output showed no containers.

Next, I removed the two images:

```powershell
docker rmi hello-world
docker rmi ubuntu
```

Finally, I verified the cleanup using:

```powershell
docker images
```

The output showed no images.

### What I learned about deleting containers and images

A container can be running or stopped. Even when a container has stopped, it still exists until it is removed.

When a container is deleted, its writable layer and any data stored only inside that layer are deleted too.

However, data stored in Docker volumes or in folders on the host computer through bind mounts can remain after the container is deleted.

Images can be reused to create new containers, so developers do not always need to delete them. For this particular exercise, I removed them because the cleanup task required it.

### Screenshot: Cleaning up containers and images

![Docker cleanup](screenshots/04-docker-cleanup.png)

---

## Day 1 Summary: What I learned

By completing Day 1, I learned:

- What Docker is and the problem it solves.
- How Dockerfiles, images and containers relate to one another.
- The difference between containerization and virtualization.
- How Docker Hub is used to store and share images.
- The role of the Docker Client and daemon.
- How to run a Hello World container.
- How to start and interact with an Ubuntu container.
- How to inspect images and containers.
- The difference between running and stopped containers.
- How to remove containers and images.
- Why persistent storage matters when working with containers.

**Day 1 completed.**