# Django To-Do Application in Docker

A containerized version of the existing Lab Experiment 15 Django To-Do application. SQLite is configured to write to `docker-data/` on the host through a mount at `/app/data`; reusing that same mount is the persistence mechanism for container replacement.

## Application and technologies

- Python 3.12 and Django 4.2.30
- Django templates and ORM
- SQLite database
- Docker image: `todo-app:v1`
- Docker container: `todo-app`

The existing application supports creating tasks, viewing the task list, updating completion state with **Toggle**, and deleting tasks. The storage backend is SQLite.

## Local setup

From this directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver 127.0.0.1:8000
```

Open <http://127.0.0.1:8000/>. A local run uses `db.sqlite3` in the project directory unless `TODO_DB_PATH` is set.

## Build the Docker image

From this directory:

```bash
docker build -t todo-app:v1 .
docker images todo-app
```

## Run the container

```bash
docker run -d \
  --name todo-app \
  -p 8080:8000 \
  -v "$(pwd)/docker-data:/app/data" \
  todo-app:v1
```

Open <http://127.0.0.1:8080/>. The app listens on `0.0.0.0:8000` inside the container; port 8080 on the host maps to container port 8000.

## Volume mapping and persistence

The host directory `docker-data/` is mounted at `/app/data` in the container. Django uses `/app/data/db.sqlite3` for its SQLite database in Docker. The container startup command runs migrations against that database before starting the web server. The stop/remove/recreate check below is required to verify persistence in the target Docker environment.

To verify persistence manually:

1. Create a task in the web interface and note its title.
2. Check that the database file exists on the host with `ls -l docker-data/db.sqlite3`.
3. Stop and remove the container:

   ```bash
   docker stop todo-app
   docker rm todo-app
   ```

4. Recreate it with the same image and volume mapping:

   ```bash
   docker run -d \
     --name todo-app \
     -p 8080:8000 \
     -v "$(pwd)/docker-data:/app/data" \
     todo-app:v1
   ```

5. Reload <http://127.0.0.1:8080/> and confirm the task remains.

## Useful Docker commands

```bash
docker ps
docker logs todo-app
docker exec todo-app ls -la /app/data
docker stop todo-app
docker rm todo-app
```

The `docker-data/` database is runtime data and is excluded from Git and the Docker build context. The checked-in `.gitkeep` preserves the empty directory in the repository.

## How to Make It (Step by Step)
1. Create the Django project (`django-admin startproject todo_project .`) and app (`python manage.py startapp todo`).
2. Define the `Task` model in `todo/models.py`, configure CRUD views (`task_list`, `add_task`, `toggle_task`, `delete_task`) in `todo/views.py`, wire routes in `todo/urls.py`, and add templates/CSS under `todo/templates/` and `todo/static/`.
3. Configure `todo_project/settings.py` to read `TODO_DB_PATH` so SQLite writes to `/app/data/db.sqlite3` inside Docker while defaulting to local `db.sqlite3`.
4. Add `requirements.txt`, `.dockerignore`, and a `Dockerfile` based on `python:3.12` that installs dependencies, runs `manage.py migrate`, and launches Gunicorn/Django on `0.0.0.0:8000`.
5. Create `docker-data/.gitkeep` to hold the host-mounted SQLite database directory.

## How to Do / Run It (Step by Step)
1. **Option A — Run locally:**
   ```bash
   cd Lab/Lab-Experiment-15
   python3 -m venv .venv && source .venv/bin/activate
   python -m pip install -r requirements.txt
   python manage.py migrate
   python manage.py runserver 127.0.0.1:8000
   ```
2. **Option B — Run in Docker with persistent storage:**
   ```bash
   cd Lab/Lab-Experiment-15
   docker build -t todo-app:v1 .
   docker run -d --name todo-app -p 8080:8000 -v "$(pwd)/docker-data:/app/data" todo-app:v1
   ```
3. Open `http://127.0.0.1:8080/` (Docker) or `http://127.0.0.1:8000/` (local), add tasks, toggle completion, and delete tasks.
4. Stop/remove the container and recreate it with the same `-v "$(pwd)/docker-data:/app/data"` mount to verify tasks persist across container replacements.

## Code Snippet
Excerpts from `todo/models.py` and `Dockerfile`:

```python
class Task(models.Model):
    title = models.CharField(max_length=200)
    completed = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title
```

```dockerfile
FROM python:3.12-slim
ENV TODO_DB_PATH=/app/data/db.sqlite3
WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["sh", "-c", "python manage.py migrate --noinput && python manage.py runserver 0.0.0.0:8000"]
```


