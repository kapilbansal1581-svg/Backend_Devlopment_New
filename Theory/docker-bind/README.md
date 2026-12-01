# Docker Bind Mount Example

**Course:** Backend Development  
**Author:** Kapil Bansal  
**SAP ID:** 590013479

This folder demonstrates how to share a file from the host machine with a Docker container using a bind mount.

## Files

- `test.txt` — a host file containing `Hello from Mac`.

## Run the Example

From this directory, run:

```bash
docker run --rm \
  --mount type=bind,source="$(pwd)",target=/app,readonly \
  ubuntu:latest \
  cat /app/test.txt
```

Expected output:

```text
Hello from Mac
```

The current directory is mounted at `/app` inside a temporary Ubuntu container. The `readonly` option prevents the container from modifying host files, and `--rm` removes the container after the command finishes.

## How to Make It (Step by Step)

1. Create `Theory/docker-bind/`.
2. Create `test.txt` containing `Hello from Mac`.
3. Prepare a `docker run` command using `--mount type=bind,source="$(pwd)",target=/app,readonly` so the host directory is exposed read-only inside `/app`.

## How to Do / Run It (Step by Step)

1. Ensure Docker Desktop / Docker Engine is running.
2. Navigate to `Theory/docker-bind/` and run the bind-mount command above.
3. Verify `Hello from Mac` is printed from `/app/test.txt` inside the Ubuntu container.
4. Edit `test.txt` on the host and re-run the command to observe immediate host-to-container file synchronization without rebuilding any image.

## Code Snippet

Host file `test.txt` and its container bind-mount invocation:

```text
Hello from Mac
```

```bash
docker run --rm --mount type=bind,source="$(pwd)",target=/app,readonly ubuntu:latest cat /app/test.txt
```


