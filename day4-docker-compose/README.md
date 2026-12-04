# Day 4: Docker Compose – Running Multiple Containers Together

## Introduction

For Day 4 of my 7-Day Docker Challenge, I explored **Docker Compose** and learned how to run multiple containers together using a single configuration file.

In the previous days, I worked with individual containers. Today, I wanted to understand how Docker manages applications that depend on multiple services.

My practical exercise involved running an Apache website and a MySQL database using Docker Compose.

## 1. What is Docker Compose?

Docker Compose is a tool that allows developers to define and run multi-container applications using a YAML configuration file.

Instead of running each container separately with multiple `docker run` commands, I can define the services in one file and start them together using:

```powershell
docker compose up -d
```

### Why use Docker Compose?

- It simplifies managing multiple containers.
- It keeps application configuration in one file.
- It makes starting and stopping services easier.
- It automatically creates a network for services to communicate.
- It makes application environments easier to reproduce.

## 2. Understanding important concepts

**Docker Compose:** The tool used to manage multiple containers.

**docker-compose.yml:** The YAML file that defines the application's services and their configurations.

**Services:** The components defined in the Compose file, such as `website` and `database`.

**Environment variables:** Configuration values passed to containers. For example, MySQL uses environment variables to configure its root password and create a database.

## 3. Setting up the project

I created a folder named `day4-docker-compose` inside my main challenge repository.

My project contained:

- `index.html`
- `docker-compose.yml`
- `screenshots/`

I created a simple HTML page welcoming visitors and explaining that the website was running with Docker Compose.

## 4. Creating the Docker Compose file

I created a `docker-compose.yml` file with two services:

```yaml
services:
  website:
    image: httpd:2.4
    ports:
      - "8080:80"
    volumes:
      - .:/usr/local/apache2/htdocs/

  database:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: terry123
      MYSQL_DATABASE: terrydb
```

### Understanding the configuration

**Website service**
- Uses the official Apache HTTP Server image (`httpd:2.4`).
- Maps port 8080 on my computer to port 80 inside the container.
- Uses a bind mount to connect my project folder to Apache's web directory.

**Database service**
- Uses the MySQL 8.0 image.
- Sets the MySQL root password using an environment variable.
- Automatically creates a database named `terrydb` during initialisation.

The password above was used for this learning exercise only, not as a production credential.

## 5. Running multiple containers

I started both services using:

```powershell
docker compose up -d
```

Docker Compose downloaded the required images because they were not available locally, created a default network and started both containers.

I then checked the running containers using:

```powershell
docker ps
```

Both the Apache website and MySQL database containers were running successfully.

## 6. Testing the website

I opened the following address in my browser:

```text
http://localhost:8080
```

My welcome page displayed successfully.

This confirmed that Apache was serving my HTML file through the mapped port.

## 7. Inspecting images and services

I used:

```powershell
docker compose images
```

This displayed the images being used by the two services:

- `httpd:2.4`
- `mysql:8.0`

I also used:

```powershell
docker compose ls
docker compose ps
```

These commands helped me inspect the Compose project and check the status of its services.

## 8. Understanding Docker Compose networking

One interesting thing I learned was that Docker Compose automatically creates a default network for the project.

I checked the available networks using:

```powershell
docker network ls
```

I then inspected the Compose network:

```powershell
docker network inspect day4-docker-compose_default
```

The output showed that both the website and database containers were connected to the same bridge network.

I also learned that containers on the same Compose network can communicate using their service names.

For example, the database service can be reached using the hostname `database` on port `3306`.

Although my static HTML website did not actually connect to MySQL, the network was available to support communication if an application were configured to use the database.

## 9. Exploring container logs

I used Docker Compose logs to understand what was happening inside each service.

To view logs from all services:

```powershell
docker compose logs
```

To view only the website logs:

```powershell
docker compose logs website
```

To view only the database logs:

```powershell
docker compose logs database
```

I observed that the MySQL service produced more output because it had to initialise its database files, create `terrydb` and start accepting connections.

The Apache logs showed that the web server had started successfully and recorded requests from my browser.

## 10. Stopping and removing services

After completing the practical exercise, I explored the difference between stopping and removing containers.

First, I stopped the services:

```powershell
docker compose stop
```

I checked their status:

```powershell
docker compose ps -a
```

Both containers showed `Exited (0)`, meaning they had stopped successfully but still existed.

I then removed the containers and the Compose network:

```powershell
docker compose down
```

Finally, I verified the cleanup:

```powershell
docker compose ps -a
docker network ls
docker images
```

The containers and project network had been removed, but the downloaded images remained locally.

This helped me understand the difference between `docker compose stop` and `docker compose down`.

## 11. What I learned

By the end of Day 4, I had learned:

- What Docker Compose is and why developers use it.
- How to create and understand a `docker-compose.yml` file.
- How to define multiple services in one configuration.
- How to run Apache and MySQL together.
- How environment variables configure containers.
- How bind mounts connect local files to containers.
- How Compose automatically creates a default network.
- How containers communicate using service names.
- How to inspect images, services and container logs.
- The difference between `docker compose stop` and `docker compose down`.

## Final thoughts

Day 4 helped me understand how multiple containers can work together as part of one application environment.

What stood out to me was how much easier Docker Compose makes managing services. Instead of starting and managing each container individually, I could define everything in one YAML file and use a single command to start the application.

I also gained a better understanding of Docker networking and how services can communicate without manually configuring container IP addresses.

I'm gradually becoming more comfortable with Docker through practical exercises, troubleshooting and documenting what I learn.

**Day 4 completed. Three more days to go!** 