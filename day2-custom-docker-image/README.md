Day 2: Building a Custom Docker Image

Overview

Today I learned how to build my own custom Docker image using a Dockerfile and run a simple website using Apache.

What I Learned

1. Docker Image vs Container

A Docker image is like a recipe or template. It contains the application and everything needed to run it. A container is created when that image is run.

2. What is a Dockerfile?

A Dockerfile is a text file containing instructions that tell Docker how to build an image. It makes image creation repeatable.

3. Why Do We Need a Dockerfile?

A Dockerfile provides instructions such as which base image to use and which application files to include. It allows Docker to build a custom image using docker build.

4. What Happens When HTML Changes?

Changing the HTML file after building an image does not automatically update the existing image or running container. I had to rebuild the image and recreate the container to see my changes.

Practical Implementation

I created a simple HTML webpage and used the official Apache HTTP Server image as my base image.

Dockerfile

FROM httpd:2.4

COPY index.html /usr/local/apache2/htdocs/index.html

Commands Used

Build the custom image:

docker build -t terry-whale .

Run the container:

docker run -d -p 8080:80 --name terry-website terry-whale

Check running containers:

docker ps

I accessed my website through:

http://localhost:8080

Testing Changes

After editing my index.html file, I discovered that the changes did not automatically appear on the running website.

I rebuilt the image and recreated the container so that the updated HTML file could be included.

Cleanup

After testing the website, I cleaned up the Docker resources.

Stop the container:

docker stop terry-website

Remove the container:

docker rm terry-website

Remove the custom image:

docker rmi terry-whale

I verified the cleanup using:

docker ps -a
docker images

Challenges and Reflection

One challenge was understanding why editing my HTML file did not immediately change the website. I learned that Docker images are snapshots, so I needed to rebuild the image and recreate the container to include my changes.

This challenge helped me understand how Dockerfiles are used to create custom images, how containers run applications, and how port mapping allows me to access a website running inside a container through my browser.

Day 2 completed.