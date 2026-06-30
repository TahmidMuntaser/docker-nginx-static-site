# Docker Static Website

This project demonstrates how to containerize a simple static HTML website using Docker and Nginx.

## Project Files

```text
.
├── Dockerfile
├── index.html
└── README.md
```

## Prerequisites

* Docker Desktop installed and running

## Build the Docker Image

Open a terminal in the project directory and run:

```bash
docker build -t IMAGE_NAME .
```

## Run the Docker Container

```bash
docker run -d -p host_port:container_port --name CONT_NAME IMAGE_NAME
```

## View the Website

Open your browser and visit:

```
http://localhost:<hostport>
```

## Check Running Containers

```bash
docker ps
```

## View Container Logs

```bash
docker logs CONT_NAME
```

## Stop the Container

```bash
docker stop CONT_NAME
```

## Remove the Container

```bash
docker rm CONT_NAME
```

## Remove the Docker Image (Optional)

```bash
docker rmi IMAGE_NAME
```
