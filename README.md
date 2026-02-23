# iRecMan - Dockerized Web Application

This project containerizes the "Discover Mysore" website using Docker and nginx.

## Prerequisites

- Docker installed on your system
- Docker Compose (optional, for easier management)

## Building the Docker Image

### Using Docker directly:

```bash
docker build -t irecman:latest .
```

### Using Docker Compose:

```bash
docker-compose build
```

## Running the Container

### Using Docker directly:

```bash
docker run -d -p 8080:80 --name irecman-app irecman:latest
```

### Using Docker Compose:

```bash
docker-compose up -d
```

## Accessing the Application

Once the container is running, access the application at:

```
http://localhost:8080
```

## Stopping the Container

### Using Docker:

```bash
docker stop irecman-app
docker rm irecman-app
```

### Using Docker Compose:

```bash
docker-compose down
```

## Container Details

- **Base Image:** nginx:alpine (lightweight, ~40MB)
- **Port:** 80 (mapped to 8080 on host)
- **Features:**
  - Gzip compression enabled
  - Security headers configured
  - Static asset caching (1 year)
  - Health checks enabled
  - Auto-restart on failure

## Viewing Logs

### Docker:

```bash
docker logs irecman-app
```

### Docker Compose:

```bash
docker-compose logs -f irecman
```

## Image Size

The final Docker image is approximately **40-50 MB**, making it lightweight and efficient for deployment.

## Repository

GitHub remote: `https://github.com/Manoj-irec/proj1.git`
