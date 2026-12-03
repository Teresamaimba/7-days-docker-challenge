Day 3: Docker Volumes and Bind Mounts

Overview

On Day 3 of my 7 Days of Docker Challenge, I learned how Docker volumes and bind mounts work. I focused on connecting a folder from my local machine to a running container so that changes to my website files could be seen without rebuilding the Docker image.

What I Learned

A Docker volume is a storage mechanism managed by Docker that allows data to persist beyond a container's lifecycle.

A bind mount connects an existing folder or file on the host machine to a location inside a container.

The COPY instruction in a Dockerfile copies files into an image during the build process.

A bind mount makes changes to local files available inside the running container without rebuilding the image.

Practical Implementation

I reused my Day 2 website project and the official Apache image (httpd:2.4).

I started the container using:

docker run -d -p 8080:80 --name terry-volume-website -v "${PWD}:/usr/local/apache2/htdocs/" httpd:2.4

This command:

Ran the container in detached mode.

Mapped port 8080 on my computer to port 80 inside the container.

Mounted my local project folder into Apache's web directory.

I accessed the website through http://localhost:8080.

Testing Live Updates

I edited and saved my index.html file on my computer, then refreshed the browser.

The changes appeared immediately without rebuilding the Docker image or restarting the container.

This worked because the bind mount connected my local folder directly to the container's Apache web directory.

Verifying the Mount

I used:

docker inspect terry-volume-website

Under the Mounts section, I confirmed:

Type: bind

Source: My local project folder

Destination: /usr/local/apache2/htdocs

RW: true

Managing and Cleaning Up

I used the following commands:

docker volume ls
docker ps
docker stop terry-volume-website
docker rm terry-volume-website
docker ps -a

The Docker volume list was empty because I used a bind mount rather than a Docker-managed volume.

After removing the container, my local project files remained on my computer. However, the website stopped running because its Apache container had been removed.

Reflection

What surprised me most was how quickly changes appeared in the browser without rebuilding the image.

I learned that bind mounts are useful during development because I can edit files locally and see the updates in the running container.

I also learned the difference between COPY and a bind mount. COPY places files into an image during the build, while a bind mount connects files from my computer to a running container.

The most important lesson was understanding that deleting a container does not automatically delete files stored on the host machine.

Screenshots

Screenshots showing the running container, website before and after editing, mount inspection, and cleanup are available in the screenshots folder.