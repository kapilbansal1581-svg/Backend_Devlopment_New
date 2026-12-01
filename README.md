# Backend Development

**Author:** Kapil Bansal  
**SAP ID:** 590013479  

---

## Repository Structure

### Lab Experiments

- **[Experiment 1](Lab/Lab-Experiment-1/README.md)** ([Report](Lab/Lab-Experiment-1/report.md)): HTML5 elements showcase with semantic layout, tables, lists, media, and form controls.
- **[Experiment 5](Lab/Lab-Experiment-05/README.md)** ([Report](Lab/Lab-Experiment-05/report.md)): JavaScript exercises covering arrays, objects, functions, and an in-memory library collection.
- **[Experiments 7 & 8](Lab/Lab-Experiment-07-08/README.md)** ([Report](Lab/Lab-Experiment-07-08/report.md)): Interactive browser to-do application demonstrating ES6 syntax, DOM rendering, and event delegation.
- **[Experiment 9](Lab/Lab-Experiment-09/README.md)**: AJAX examples consuming HTML, XML, and JSON through `fetch()`, `DOMParser`, and partial-page updates.
- **[Experiment 10](Lab/Lab-Experiment-10/README.md)**: jQuery selectors, style and DOM updates, effects, and asynchronous retrieval with `$.ajax()` and `$.getJSON()`.
- **[Experiment 11](Lab/Lab-Experiment-11/README.md)**: Interactive academic portal using HTML, CSS, JavaScript, and AJAX with JSON/XML toggling and client-side filtering.
- **[Experiment 12A](Lab/Lab-Experiment-12A/README.md)** ([Report](Lab/Lab-Experiment-12A/report.md)): Express.js backend tasks covering basic routes, calculator API, student API, EJS timetable, and form handling.
- **[Experiment 12B](Lab/Lab-Experiment-12B/README.md)** ([Report](Lab/Lab-Experiment-12B/report.md)): Express demonstrations for cookies, sessions, and authentication workflows.
- **[Experiment 13A](Lab/Lab-Experiment-13A/README.md)** ([Report](Lab/Lab-Experiment-13A/report.md)): Express and MongoDB/Mongoose user-management application featuring schema design, signup, login, and listing.
- **[Final Examination (Evalution)](Evalution/README.md)** ([Report](Evalution/report.md)): Dockerized Django Todo app with SQLite data stored in a host-mounted volume.
- **[Experiment 15](Lab/Lab-Experiment-15/README.md)** ([Report](Lab/Lab-Experiment-15/report.md)): Containerized Django Todo project using MVT, SQLite persistence, and Docker volume mounts.
- **[Lab Evaluation 01](Lab/Lab-Evaluation-01/README.md)**: Eisenhower-matrix Todo application with Node, Express, EJS, PostgreSQL, categorization, search, and CRUD.
- **[Lab Examination](Lab/Lab-Examination/README.md)** ([Report](Lab/Lab-Examination/report.md)): Server-rendered MongoDB Notes application using Express, EJS, and the native MongoDB driver.

---

### Theory Lectures & Assignments

- **[Assignment 1](Theory/Assignment%201/README.md)** ([Report](Theory/Assignment%201/report.md)): A `localStorage`-powered in-browser Notes / Todo manager with editing and status tracking.
- **[Assignment 2](Theory/Assignment%202/README.md)** ([Written Report](Theory/Assignment%202/590013479_assignment2.md)): PostgreSQL used as both relational and document storage through `jsonb`, including hybrid modeling, GIN indexes, containment queries, updates, and MongoDB comparison.
- **[Lecture 3](Theory/Lecture3/report.md)**: Backend routes and responses across Node HTTP, Express + EJS, and Flask.
- **[Lecture 4](Theory/Lecture%204/report.md)**: HTTP requests, headers, and API inspection with Browser DevTools, cURL, Postman, and `fetch`.
- **[Lecture 5](Theory/Lecture%205/report.md)**: FastAPI REST CRUD APIs with Pydantic validation and Swagger/ReDoc documentation.
- **[Lecture 6](Theory/Lecture%206/report.md)**: Express implementations of sessions, cookies, and query strings.
- **[Lecture 7](Theory/Lecture%207/report.md)**: `localStorage`, `sessionStorage`, JSON serialization, and an interactive Notes web app.
- **[Lecture 8](Theory/Lecture%208/report.md)**: Server-side rendering and static-content delivery using Express/EJS and FastAPI/Jinja2.
- **[Lecture 13](Theory/Lecture%2013/report.md)**: PostgreSQL and MongoDB foundations, student schemas, queries, and SQL-versus-NoSQL comparison.
- **[Lecture 14](Theory/Lecture%2014/report.md)**: Library database schema design and order normalization through 1NF, 2NF, and 3NF.
- **[Lecture 15](Theory/Lecture%2015/README.md)** ([Report](Theory/Lecture%2015/report.md)): Relational data modeling with SQLAlchemy/FastAPI, Pydantic validation, and Mongoose schema validation.
- **[Lecture 26](Theory/Lecture%2026/report.md)**: Django student-management API with REST endpoints, migrations, and SQLite.
- **[Lecture 27](Theory/Lecture%2027/report.md)**: Django middleware and request-timing logging.
- **[Lecture 28](Theory/Lecture%2028/report.md)**: Integrating third-party APIs in Django with timeouts, error handling, and mocked tests.
- **[Lecture 29](Theory/Lecture%2029/report.md)**: Testing and debugging Django applications with `TestCase`, `SimpleTestCase`, and Django Debug Toolbar.
- **[Lecture 30](Theory/Lecture%2030/report.md)**: Security, authentication, staff checks, and model-permission authorization in Django.
- **[Lectures 37–39](Theory/Lecture%2037-39/README.md)** ([Report](Theory/Lecture%2037-39/report.md)): Student API implemented in both FastAPI and Express with identical route contracts and Dockerfiles.
- **[docker-bind](Theory/docker-bind/README.md)**: Docker bind-mount exercise showing host-to-container file synchronization.
- **[docker-build](Theory/docker-build/README.md)**: Nginx container built with a custom Dockerfile and orchestrated with Docker Compose.
- **[express-project](Theory/express-project/README.md)**: Standalone Express server configured for containerized execution.

---

## Published Site

The GitHub Pages website for this Backend Development coursework is available at:  
[https://kapilbansal1581-svg.github.io/Backend_Devlopment_New/](https://kapilbansal1581-svg.github.io/Backend_Devlopment_New/)

The site provides direct navigation to all Lab experiments, Theory materials, assignments, and formatted reports maintained in this repository.

---

## How to Make & Use This Repository (Step by Step)

### How to Make the Portfolio Structure
1. Organize coursework into two top-level folders: `Lab/` for lab experiments/evaluations and `Theory/` for lecture tasks and assignments.
2. Add a `README.md` (and/or `report.md`) inside each experiment or lecture folder documenting objectives, code structure, and step-by-step setup/run instructions.
3. Add `.nojekyll` and `.gitignore` at the repository root so GitHub Pages serves all static files without Jekyll interference and excludes `node_modules/`, `.venv/`, and `.env`.
4. Build `index.html` as the portfolio landing page and `report.html` as a client-side Markdown viewer that renders any `Lab/` or `Theory/` `.md` report via `?path=...`.

### How to Do / Run Locally (Step by Step)
1. Clone the repository:
   ```bash
   git clone https://github.com/kapilbansal1581-svg/Backend_Devlopment_New.git
   cd Backend_Devlopment_New
   ```
2. Preview the portfolio website locally over HTTP (required for `report.html` to `fetch()` Markdown files):
   ```bash
   python3 -m http.server 8000
   ```
   Open `http://127.0.0.1:8000/` in your browser.
3. To run any individual Lab experiment or Theory project, open its folder and follow the **How to Make It** and **How to Do / Run It** steps in that folder's `README.md`.

### Code Snippet (Portfolio Report Loader)
`index.html` rewrites repository report links so `report.html` renders any `Lab/` or `Theory/` Markdown file dynamically in the browser:

```javascript
document.querySelectorAll('.report').forEach(link => {
  const marker = '/blob/main/';
  const path = new URL(link.href).pathname.split(marker)[1];
  if (path) link.href = `report.html?path=${encodeURIComponent(decodeURIComponent(path))}`;
});
```


