# Docker Build Example

**Course:** Backend Development  
**Author:** Kapil Bansal  
**SAP ID:** 590013479

This folder demonstrates two ways to run an Nginx web server with Docker:

- `Dockerfile` — builds an Ubuntu-based image and installs Nginx.
- `compose.yaml` — starts the official `nginx` image with Docker Compose on host port `8082`.

## Build and Run the Dockerfile Image

From this directory, run:

```bash
docker build -t theory-nginx .
docker run --rm -p 8082:80 theory-nginx
```

Open `http://localhost:8082` in a browser.

## Run with Docker Compose

```bash
docker compose up
```

The Compose configuration starts a container named `compose-nginx` and maps port `8082` on the host to port `80` in the container. Stop it with:

```bash
docker compose down
```

## How to Make It (Step by Step)

1. Create `Theory/docker-build/`.
2. Write `Dockerfile` starting from `FROM ubuntu:latest`, installing Nginx (`RUN apt update && apt install -y nginx`), and running Nginx in the foreground (`CMD ["nginx", "-g", "daemon off;"]`).
3. Write `compose.yaml` defining a `web` service using `image: nginx`, `container_name: compose-nginx`, and port mapping `"8082:80"`.

## How to Do / Run It (Step by Step)

1. Start Docker Desktop / Docker Engine and navigate to `Theory/docker-build/`.
2. To test the custom image: run `docker build -t theory-nginx .`, then `docker run --rm -p 8082:80 theory-nginx`, and open `http://localhost:8082`.
3. Stop that container (`Ctrl+C`), then test Compose: run `docker compose up`, verify `http://localhost:8082`, and clean up with `docker compose down`.

## Code Snippets

Contents of `Dockerfile` and `compose.yaml`:

```dockerfile
FROM ubuntu:latest

RUN apt update && apt install -y nginx

CMD ["nginx", "-g", "daemon off;"]
```

```yaml
services:
  web:
    image: nginx
    container_name: compose-nginx
    ports:
      - "8082:80"
```


