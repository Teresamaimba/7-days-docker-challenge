# Day 3: Docker Volumes and Bind Mounts

## Overview

Today, I explored how Docker handles data using volumes and bind mounts. I learned how to connect a folder from my computer to a running container and update my website without rebuilding the Docker image.

## 1. What I Learned

Before starting the practical exercise, I looked into these concepts:

- **Docker Volumes:** Storage managed by Docker that allows data to persist beyond a container's lifecycle.
- **Bind Mounts:** Connect an existing file or folder on my computer (host) to a location inside a container.
- **COPY:** A Dockerfile instruction that copies files into an image during the build process.

The main difference is that `COPY` places files into an image when it is built, while a bind mount connects local files directly to a running container.

## 2. Practical Implementation

I reused my Day 2 website project and the official Apache image, `httpd:2.4`.

From my `day2-custom-docker-image` folder, I ran:

```powershell
docker run -d -p 8080:80 --name terry-volume-website -v "${PWD}:/usr/local/apache2/htdocs/" httpd:2.4
```

This command:
- Started the container in detached mode.
- Mapped port `8080` on my computer to port `80` inside the container.
- Mounted my local project folder into Apache's web directory.

I then opened `http://localhost:8080` to view my website.

## 3. Testing Live Updates

To test the bind mount, I edited and saved my `index.html` file on my computer and refreshed the browser.

The changes appeared immediately without rebuilding the image or restarting the container.

This worked because the bind mount allowed Apache to access the updated file directly from my local folder.

## 4. Verifying the Mount

I used the following command to inspect the running container:

```powershell
docker inspect terry-volume-website
```

Under the `Mounts` section, I confirmed:

| Property | Result |
|---|---|
| Type | `bind` |
| Source | Local Day 2 project folder |
| Destination | `/usr/local/apache2/htdocs` |
| RW | `true` |

This confirmed that my local folder was successfully connected to Apache's web directory.

## 5. Managing and Cleaning Up

I used these commands to check Docker storage and manage the container:

```powershell
docker volume ls
docker ps
docker stop terry-volume-website
docker rm terry-volume-website
docker ps -a
```

The `docker volume ls` command returned an empty list because I used a bind mount rather than a Docker-managed volume.

After stopping and removing the container, I checked my local project folder and confirmed that my files were still there. The website was no longer accessible because its Apache container had been removed.

## 6. What I Took Away

What surprised me most was how quickly changes appeared in the browser without rebuilding the image.

I now understand why bind mounts are useful during development: I can edit files on my computer and see the changes in a running container.

I also learned that deleting a container does not automatically delete files stored on the host machine.

## Screenshots

The `screenshots` folder contains evidence of:

- The running Apache container.
- The website before and after editing.
- The bind mount configuration from `docker inspect`.
- Container cleanup and verification that local files remained available.
