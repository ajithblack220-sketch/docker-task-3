# docker-task-3
Custom Nginx Docker Image using Docker Compose

# Docker Task 3 – Custom Nginx Deployment

## Project Overview

This project demonstrates how to build a custom Nginx Docker image and deploy it using Docker Compose on AWS EC2.

## Technologies Used

- AWS EC2
- Docker
- Docker Compose
- Nginx
- Linux
- Docker Hub
- GitHub

## Project Structure

```text
docker-task-3/
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── .dockerignore
├── README.md
├── html/
│   └── index.html
└── screenshots/
```

## Implementation Steps

1. Created an AWS EC2 instance using Amazon Linux.
2. Installed Docker and Docker Compose.
3. Created a custom Nginx Dockerfile.
4. Configured Nginx using nginx.conf.
5. Created a sample HTML website.
6. Configured Docker Compose for deployment.
7. Configured a bind mount from `/var/opt/nginx` to `/usr/share/nginx/html`.
8. Built the custom Docker image.
9. Deployed the Nginx container using Docker Compose.
10. Published the custom image to Docker Hub.

## Volume Bind Mount

```yaml
volumes:
  - /var/opt/nginx:/usr/share/nginx/html:ro
```

Host directory: `/var/opt/nginx`

Container directory: `/usr/share/nginx/html`

Mount mode: Read-only.

## Docker Commands

Build image:

```bash
sudo docker compose build
```

Start container:

```bash
sudo docker compose up -d
```

Check running containers:

```bash
sudo docker ps
```

Check images:

```bash
sudo docker images
```

Check logs:

```bash
sudo docker logs custom-nginx
```

Stop deployment:

```bash
sudo docker compose down
```

## Docker Hub Image

[View Custom Nginx Image](https://hub.docker.com/r/ajithcloud/custom-nginx-task3)

Image name:

`ajithcloud/custom-nginx-task3:latest`

## Application Access

Open the EC2 public IPv4 address in a browser using HTTP port 80.

## Screenshots

The screenshots folder contains the implementation and deployment output.

## Conclusion

Successfully created a custom Nginx Docker image, deployed it using Docker Compose on AWS EC2, configured the required bind mount at `/var/opt/nginx`, and published the image to Docker Hub.
