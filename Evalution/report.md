# Final Examination Report: Containerized Todo Application

## 1. Aim
Containerize a Django Todo application and persist its SQLite database across container replacement.

## 2. Objective
Build and run the application in Docker, publish its port, mount a host directory for data, and demonstrate retained records after container recreation.

## 3. Problem Statement
Container filesystems are disposable. The SQLite database must be stored under `/app/data` and backed by the host's `docker-data/` directory.

## 4. Theory / Concepts
Docker images package application code and dependencies. Containers run images. Port publishing maps a host port to the container, while bind mounts keep data in a host directory independent of the container lifecycle.

## 5. Technologies and Tools Used
Python 3.12, Django 4.2.30, SQLite, Docker, HTML templates, and CSS.

## 6. System / Project Structure
The project contains `Dockerfile`, `.dockerignore`, `requirements.txt`, Django application/project modules, `docker-data/`, `README.md`, and screenshots under `evidence/`.

## 7. Implementation
The Todo app supports creating and viewing tasks, toggling completion, and deleting tasks. The Dockerfile installs Django, copies the source, runs migrations at startup, and serves on `0.0.0.0:8000`. `TODO_DB_PATH` is set to `/app/data/db.sqlite3` in the image.

## 8. Important Code Explanation
The Docker run command maps `$(pwd)/docker-data` to `/app/data`, keeping the SQLite file on the host. Reusing that same mount on a replacement container is the persistence mechanism.

## 9. Execution / Testing
Build and start from inside `Evalution/`:

```bash
docker build -t todo-app:v1 .
docker run -d --name todo-app -p 8080:8000 \
  -v "$(pwd)/docker-data:/app/data" todo-app:v1
```

Inspect with `docker ps`, `docker logs todo-app`, and `docker exec todo-app ls -la /app/data`. To verify persistence, create a task, run `docker stop todo-app` and `docker rm todo-app`, then run the same `docker run` command again and confirm the task is still displayed at <http://localhost:8080/>.

## 10. Output / Results
The screenshots embedded in `README.md` show a Docker image build completing, Docker Desktop displaying a running container with `8080:8000` mapped, and the Todo app displaying two records. The duplicate terminal attachment is documented as such.

## 11. Observations
The submitted images support the build, running-container, port-mapping, and browser-output claims. They do not document the host database file or the complete persistence cycle.

## 12. Challenges and Solutions
The first build was attempted from the repository root, which has no Dockerfile. Running the build from the `Evalution/` folder uses the correct build context.

## 13. Learning Outcomes
The experiment demonstrates image building, container execution, port mapping, bind mounts, and persistent application storage.

## 14. Conclusion
The project is configured to run in Docker with a host-mounted SQLite database. A screenshot of the stop/remove/recreate test with the same task still present remains outstanding.
