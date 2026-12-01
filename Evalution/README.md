# Final Examination: Containerized Todo Application

## 1. Aim
Containerize an existing Todo web application with Docker and preserve its records outside the container.

## 2. Objective
Build and run a Django application in a Docker container, publish it on a host port, mount a local data directory, and retain Todo records after removing and recreating the container.

## 3. Problem Statement
A container's writable filesystem is temporary. The application must store its SQLite database in a mounted host directory so task records remain available after the container is replaced.

## 4. Theory / Concepts
Docker packages an application and its dependencies in an image. A container runs that image. Port publishing (`8080:8000`) makes the app reachable from the host. A bind mount (`docker-data:/app/data`) connects a local directory to the app's database directory, preserving data independently of the container lifecycle.

## 5. Technologies and Tools Used
- Python 3.12 and Django 4.2.30
- SQLite database
- Docker and Docker Desktop
- HTML templates and CSS

## 6. System / Project Structure
```text
Evalution/
├── Dockerfile
├── .dockerignore
├── README.md
├── report.md
├── requirements.txt
├── manage.py
├── todo/                 # Todo model, CRUD views, templates, styles, migration
├── todo_project/         # Django configuration and app entry points
├── docker-data/          # Host-mounted SQLite database directory
└── evidence/             # Submitted Docker and browser screenshots
```

## 7. Implementation
The Django Todo app supports creating tasks, viewing the list, updating a task's completion status with **Toggle**, and deleting tasks. The Dockerfile uses `python:3.12-slim`, installs the pinned Django dependency, copies the application, and exposes port 8000. At startup it runs database migrations and starts Django on `0.0.0.0:8000`. SQLite uses `/app/data/db.sqlite3` in Docker, backed by the host's `docker-data/` directory.

## 8. Important Code Explanation
The database path is configurable through `TODO_DB_PATH` in `todo_project/settings.py`. The Docker image sets it to `/app/data/db.sqlite3`; the run command mounts `$(pwd)/docker-data` there. The same host folder must be mounted when recreating the container for records to persist.

## 9. Execution / Testing
From this directory, build and start the application:

```bash
docker build -t todo-app:v1 .
docker run -d \
  --name todo-app \
  -p 8080:8000 \
  -v "$(pwd)/docker-data:/app/data" \
  todo-app:v1
```

Open <http://localhost:8080/>. Useful inspection commands:

```bash
docker ps
docker logs todo-app
docker exec todo-app ls -la /app/data
```

To demonstrate persistence, create a task, stop and remove the container, then start it again with the same volume mapping:

```bash
docker stop todo-app
docker rm todo-app
docker run -d --name todo-app -p 8080:8000 \
  -v "$(pwd)/docker-data:/app/data" todo-app:v1
```

Reload the page and confirm the task remains. The screenshots below document the submitted Docker build, running container, and app state. They do not show the full stop/remove/recreate persistence cycle.

## 10. Output / Results

### Docker Desktop container

![Docker Desktop showing the running todo-app container and 8080:8000 port mapping](evidence/docker-desktop-container.png)

### Todo application in the browser

![Todo application displaying saved tasks](evidence/todo-app-browser.png)

### Docker build output — terminal capture 1

![Terminal showing Docker build completion and container commands](evidence/docker-build-terminal-1.png)

### Docker build output — terminal capture 2

![Second supplied terminal screenshot showing Docker build completion](evidence/docker-build-terminal-2.png)

The two terminal screenshots supplied are identical captures.

## 11. Observations
The submitted screenshots show a running `todo-app` container, the host-to-container port mapping, the Todo page with saved tasks, and a completed Docker image build. The application data is intended to live in the mounted `docker-data/` folder.

## 12. Challenges and Solutions
The first build attempt was run from the repository root, where no Dockerfile exists. Changing into the `Evalution/` folder before building resolved the build-context issue. The supplied terminal screenshot shows the build completing from that folder.

## 13. Learning Outcomes
This experiment demonstrates Docker image creation, container execution, port publishing, bind mounts, and the relationship between persistent host data and replaceable containers.

## 14. Conclusion
The Django Todo application is packaged for Docker and documented with a host-mounted SQLite volume. The submitted screenshots show the image build, running container, and browser UI. A dedicated screenshot of data surviving the stop/remove/recreate sequence is still needed to document that final persistence check.

## Local setup (without Docker)

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver 127.0.0.1:8000
```

Open <http://127.0.0.1:8000/>. Local development uses `db.sqlite3` in this folder by default.
