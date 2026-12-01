# Day 2: Building a Custom Docker Image

## Overview

Today, I learned how to build a custom Docker image using a Dockerfile and run a simple website using Apache HTTP Server.

The goal was to move beyond running existing Docker images and create an image of my own.

## What I Learned

### 1. Docker Image vs. Container

A Docker image is like a recipe or template. It contains the application and everything needed to run it. A container is created when that image is run.

### 2. What Is a Dockerfile?

A Dockerfile is a text file containing instructions that tell Docker how to build an image. It makes image creation repeatable.

### 3. Why Do We Need a Dockerfile?

A Dockerfile provides instructions such as which base image to use and which application files to include. Docker uses these instructions to build a custom image.

### 4. What Happens When HTML Changes?

Changing an HTML file after building an image does not automatically update the image or an existing container. I had to rebuild the image and recreate the container to include the changes.

## Practical Implementation

I created a simple HTML webpage and used the official Apache HTTP Server image as my base image.

### Project Dockerfile

```dockerfile
FROM httpd:2.4

COPY index.html /usr/local/apache2/htdocs/index.html
```

**Understanding the instructions:**

- `FROM httpd:2.4` uses the official Apache HTTP Server image as the base image.
- `COPY` copies my HTML file into Apache's default web directory, where it can be served.

### Building the Custom Image

I used the following command to build my image:

```bash
docker build -t terry-whale .
```

### Running the Container

After building the image, I started a container using:

```bash
docker run -d -p 8080:80 --name terry-website terry-whale
```

The port mapping `8080:80` allowed me to access the website through port 8080 on my computer while Apache listens on port 80 inside the container.

### Verifying the Container

I checked that my container was running using:

```bash
docker ps
```

I then opened my website in the browser:

[http://localhost:8080](http://localhost:8080)

## Testing Changes

After editing my `index.html` file, I discovered that the changes did not automatically appear on the running website.

I rebuilt the image and recreated the container so that the updated HTML file could be included.

This helped me understand that containers are created from images and do not automatically pick up changes made to the original files.

## Docker Cleanup

After testing the website, I cleaned up the Docker resources.

**Stop the container:**

```bash
docker stop terry-website
```

**Remove the container:**

```bash
docker rm terry-website
```

**Remove the custom image:**

```bash
docker rmi terry-whale
```

Finally, I verified the cleanup:

```bash
docker ps -a
docker images
```

## Challenges and Reflection

One challenge was understanding why editing my HTML file did not immediately change the website. I initially expected the running container to reflect the changes automatically.

Through this exercise, I learned that I needed to rebuild the image and recreate the container.

Overall, this challenge helped me understand how Dockerfiles create custom images, how containers run applications, and how port mapping makes applications accessible through a browser.

---

**Day 2 completed.**
