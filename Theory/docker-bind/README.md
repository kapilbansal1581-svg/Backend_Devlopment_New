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
