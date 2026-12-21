# Docker Notes

## Images and Containers

- **Image**: a read-only template (app + dependencies).
- **Container**: a running instance of an image.
- Create a **Docker Hub account** to store and share images.

```bash
docker pull nginx:latest
docker images                  # list images
docker ps                      # running containers
docker ps -a                   # all containers (incl. stopped)
docker stop <name>
docker rm <name>
docker rmi <image>
```

**Run a container with port binding**

```bash
docker run -it -d -p 4000:80 --name con1 nginx:latest
```

| Flag | Meaning |
|------|---------|
| `-it` | interactive terminal |
| `-d` | detached (run in background) |
| `-p HOST:CONTAINER` | port binding |
| `--name` | give the container a name |

> **Note:** the format is `-p <host_port>:<container_port>`. Nginx listens on port **80 inside** the container, so `-p 4000:80` serves it at `http://localhost:4000`. (In the class notes the example was written as `80:4000`; double-check the order when you run it.)

**Inspect and enter a container**

```bash
docker inspect con1                 # full details (IP, mounts, config)
docker exec -it con1 bash           # open a shell inside the running container
docker logs con1
```

## Docker Networks

| # | Driver | Description |
|---|--------|-------------|
| 1 | **bridge** | Default. Containers on the same host talk through a private network |
| 2 | **host** | Container shares the host's network directly |
| 3 | **overlay** | Connects containers across multiple Docker hosts (Swarm) |
| 4 | **macvlan / ipvlan** | Container gets its own MAC/IP on the physical network |
| 5 | **none** | No networking |

```bash
docker network ls
docker network create net1
docker pull busybox
docker run -it -d --name b1 --network net1 busybox
docker network inspect net1
```

Containers on the same user-defined network can reach each other **by name**.

## Storage and Volumes

- Container storage is **ephemeral**: data is lost when the container is removed.
- To make data **persistent**, use a **volume** and mount it into the container.

```bash
docker volume create myvol
docker run -d --name web -v myvol:/usr/share/nginx/html nginx:latest
docker volume ls
docker volume inspect myvol
```

You can also bind-mount a host folder: `-v /home/user/site:/usr/share/nginx/html`.

## Push an image to Docker Hub

```bash
docker login
docker tag debian:latest <dockerhub-username>/debian:v1
docker push <dockerhub-username>/debian:v1
```

- `docker tag SOURCE TARGET` renames/tags the image with your Docker Hub username so it can be pushed.
- Pull it on any other VM with `docker pull <dockerhub-username>/debian:v1`.

## Dockerfile

A Dockerfile is a text file with the steps to build an image.

| Instruction | Purpose |
|-------------|---------|
| `FROM` | Base image (e.g. `nginx:latest`) |
| `WORKDIR` | Set the working directory |
| `RUN` | Run a command at build time |
| `COPY` | Copy files from host into the image |
| `EXPOSE` | Document the port the container listens on |
| `CMD` | Default command when the container starts |

**Example**

```dockerfile
FROM nginx:latest
WORKDIR /usr/share/nginx/html
COPY . .
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

```bash
docker build -t myapp:v1 .
docker run -d -p 8080:80 myapp:v1
docker ps -a
```

## Multi-stage builds

Use multiple `FROM` stages: build the app in one stage, then copy only the final **artifact (binary)** into a small runtime image. Result: a much smaller and more secure image.

```dockerfile
# Stage 1: build
FROM golang:1.22 AS builder
WORKDIR /app
COPY . .
RUN go build -o app .

# Stage 2: run
FROM debian:stable-slim
COPY --from=builder /app/app /usr/local/bin/app
CMD ["app"]
```

## Docker Compose and YAML

- **Docker Compose** lets you define and run **multi-container** applications from one `docker-compose.yml` file.
- **CI/CD files are written in YAML**, so DevOps engineers need to be comfortable with YAML.

### YAML basics

- Indentation with **spaces** (never tabs) defines structure.
- `key: value` for pairs, `- item` for lists.

### LEMP stack

**L**inux + **E**(N)ginx + **M**ySQL + **P**HP

```yaml
services:
  web:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./app:/var/www/html
      - ./nginx.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - php

  php:
    image: php:8-fpm
    volumes:
      - ./app:/var/www/html

  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: example
      MYSQL_DATABASE: appdb
    volumes:
      - dbdata:/var/lib/mysql

volumes:
  dbdata:
```

```bash
docker compose up -d       # start all services
docker compose ps
docker compose logs
docker compose down        # stop and remove
```

> Replace example passwords with secrets/environment files in real projects and never commit them.

### Next topic: GitHub Actions (YAML)

CI/CD workflows are defined in `.github/workflows/*.yml`.

[⬅ Back to main README](../README.md)
