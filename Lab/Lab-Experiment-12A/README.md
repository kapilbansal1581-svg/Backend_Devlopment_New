# Lab Experiment 12A: Express.js Backend Tasks

## Objective and problem
Practice routes and request/response handling through five independent servers: basic responses, calculator, student API, EJS timetable, and form submission.

## Concepts and tools
Node.js, Express.js, JavaScript, EJS, HTML/JSON, HTTP methods/statuses, route/query parameters, body parsing, and server-side rendering. There is no `package.json`; dependency versions are not pinned.

## Structure
- `Task-1-Basic-Server/server.js` — `/name`, `/roll`, `/branch`.
- `Task-2-Calculator-API/server.js` — arithmetic query routes.
- `Task-3-Student-Management/server.js` — in-memory student list/get/add API.
- `Task-4-EJS-Timetable/server.js`, `views/timetable.ejs` — timetable rendering.
- `Task-5-Form-Handling/server.js`, `views/form.ejs`, `views/result.ejs` — registration flow.
- `index.html`, task screenshots, `report.md` — existing support material.

## Setup and run
Install Node.js. In each task directory install Express (`npm install express`); install EJS too for Tasks 4 and 5 (`npm install ejs`). Run `node server.js` in one task directory at a time. All servers use port 3000. Setup is not pinned because the folder has no package manifest.

## Routes and expected output
Task 1: GET `/name`, `/roll`, `/branch`. Task 2: GET `/add?a=10&b=5` and corresponding `/subtract`, `/multiply`, `/divide`, `/modulus`, `/power`. Task 3: GET `/students`, GET `/students/:id`, POST `/students/add` with JSON. Task 4: GET `/timetable`. Task 5: GET/POST `/register` using form fields. Calculator responds with JSON; student lookup returns 404 when absent and add returns 201.

## Testing and result
Screenshots exist for selected outputs. No server or automated tests were run for this documentation update. Student/form data is not persisted.

## How to Make It (Step by Step)
1. Create `Lab/Lab-Experiment-12A/` with five task folders (`Task-1-Basic-Server` through `Task-5-Form-Handling`).
2. In **Task 1**, create `server.js` using Express to return text on `GET /name`, HTML on `GET /roll`, and JSON on `GET /branch`.
3. In **Task 2**, create `server.js` reading query parameters `a` and `b` across `/add`, `/subtract`, `/multiply`, `/divide`, `/modulus`, and `/power` and returning JSON results.
4. In **Task 3**, enable `express.json()`, maintain an in-memory `students` array, and implement `GET /students`, `GET /students/:id` (with `404` handling), and `POST /students/add` (`201`).
5. In **Task 4** and **Task 5**, configure `app.set('view engine', 'ejs')`, create `views/` templates (`timetable.ejs`, `form.ejs`, `result.ejs`), and enable `express.urlencoded({ extended: true })` for form submission.

## How to Do / Run It (Step by Step)
1. Open a terminal inside any task folder (all five bind to port `3000`, so run one at a time):
   ```bash
   cd Lab/Lab-Experiment-12A/Task-1-Basic-Server
   npm install express
   node server.js
   ```
2. For Tasks 4 and 5, install both `express` and `ejs` before starting:
   ```bash
   npm install express ejs
   node server.js
   ```
3. Test endpoints in the browser or with `curl`:
   - Task 1: `http://localhost:3000/name`, `/roll`, `/branch`
   - Task 2: `http://localhost:3000/add?a=10&b=5`
   - Task 3: `GET /students`, `GET /students/1`, `POST /students/add`
   - Task 4: `http://localhost:3000/timetable`
   - Task 5: `http://localhost:3000/register`

## Code Snippet
Excerpt from `Task-3-Student-Management/server.js` showing JSON student lookup and creation routes:

```javascript
app.get("/students/:id", (req, res) => {
    const id = Number(req.params.id);
    const student = students.find((s) => s.id === id);
    if (!student) {
        return res.status(404).json({ message: "Student not found" });
    }
    res.json(student);
});

app.post("/students/add", (req, res) => {
    const { id, name, branch } = req.body;
    const newStudent = { id, name, branch };
    students.push(newStudent);
    res.status(201).json({ message: "Student added successfully", student: newStudent });
});
```


