# Lab-Evaluation-01: Eisenhower Matrix To-Do List

Course: Backend Development Laboratory (CSFS3008P)<br>
Author: Kapil Bansal<br>
SAP ID: 590013479

## Overview

This is a full-stack, server-rendered task-management application built with Node.js, Express.js, EJS templates, and PostgreSQL. Instead of behaving as a basic task list, it applies the Eisenhower Matrix: every task is placed according to its urgency and importance.

## Purpose

The project helps a user decide whether a task should be completed immediately, planned for later, delegated, or removed. It demonstrates CRUD routes, server-side rendering, PostgreSQL queries, validation, searching, and filtering in one application.

## Features

- **Eisenhower 4-Quadrant Grid View**:
  - **Q1: Do First** (*Urgent & Important*): Immediate, high-priority actions.
  - **Q2: Schedule** (*Not Urgent & Important*): Long-term strategic activities.
  - **Q3: Delegate** (*Urgent & Not Important*): Time-sensitive tasks that can be delegated or automated.
  - **Q4: Eliminate / Drop** (*Not Urgent & Not Important*): Distractions and low-value tasks.
- **Task Management (CRUD)**:
  - Add tasks with title, description, urgency, importance, due date, and category.
  - Form validation ensuring task titles cannot be empty.
  - Delete tasks with immediate database removal.
  - Edit existing tasks (*Bonus Feature*).
- **Additional Features**:
  - **Category Filtering**: Filter tasks by tag/category (Work, Study, Personal, etc.).
  - **Keyword Search**: Instant search across titles and descriptions.
  - **Live Quadrant Indicator**: Dynamic feedback showing target quadrant as checkboxes are toggled.
  - **Due Date Tracking**: Set and display due dates for each task.
  - **Modern Glassmorphism UI**: Responsive CSS Grid layout with distinct quadrant accents and hover states.

---

## Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Node.js (v18+) with Express.js |
| **Template Engine** | EJS (Embedded JavaScript) |
| **Database** | PostgreSQL (using `pg` pool driver) |
| **Styling** | Vanilla CSS with CSS Grid & Custom Properties |
| **Configuration** | `dotenv` |

---

## Prerequisites and Database Setup

1. Ensure **Node.js** (v18 or newer) is installed.
2. Ensure **PostgreSQL** is running on your machine (default port `5432`).
3. Ensure the database specified in `.env` exists (default: `postgres`).

### Database Table Schema

The application automatically creates the `tasks` table on startup:

```sql
CREATE TABLE IF NOT EXISTS tasks (
  id SERIAL PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  is_urgent BOOLEAN DEFAULT FALSE,
  is_important BOOLEAN DEFAULT FALSE,
  due_date DATE,
  category VARCHAR(100),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

---

## Installation and Execution

### 1. Install Dependencies
```bash
npm install
```

## 2. MongoDB Database (MongoDB Compass)

The application uses MongoDB to store and manage task records. MongoDB Compass is used to view and verify the stored documents.

### Database Structure

- **Database Name:** `todo_lab`
- **Collection Name:** `tasks`

### Task Document Structure

| Field | Data Type | Description |
|---|---|---|
| `_id` | ObjectId | Unique task identifier |
| `title` | String | Name of the task |
| `description` | String | Task details |
| `isUrgent` | Boolean | Indicates whether the task is urgent |
| `isImportant` | Boolean | Indicates whether the task is important |
| `createdAt` | Date | Task creation timestamp |

### Sample MongoDB Documents

**Document 1:**

    {
      "title": "walking",
      "description": "at 5 am",
      "isUrgent": true,
      "isImportant": true,
      "createdAt": "2026-09-29T07:16:43.494Z"
    }

**Document 2:**

    {
      "title": "sleep",
      "description": "abc",
      "isUrgent": true,
      "isImportant": true,
      "createdAt": "2026-09-29T08:58:10.577Z"
    }

### Database Verification

MongoDB Compass confirms that both task documents are successfully stored in the `todo_lab` database under the `tasks` collection.

Both tasks have:
- `isUrgent: true`
- `isImportant: true`

Therefore, both tasks are classified under **Q1: DO FIRST** in the Eisenhower Matrix.

### Database Operations

The application supports the following database operations:

- **Create:** Insert new tasks into MongoDB.
- **Read:** Retrieve saved tasks from the database.
- **Update:** Modify existing task details.
- **Delete:** Remove tasks from the database.

<img width="1495" height="541" alt="image" src="https://github.com/user-attachments/assets/c08d22d7-c97e-42f1-b496-a89fa9fb224b" />


### 3. Start the Application
```bash
npm start
```
Or for development mode with automatic reload:
```bash
npm run dev
```

### 4. Access the Application
Open your web browser and navigate to:
```
http://localhost:3000
```

---

## Application Routes

| HTTP Method | Route | Description |
| :--- | :--- | :--- |
| `GET` | `/` or `/tasks` | Display Eisenhower Matrix with all tasks |
| `GET` | `/tasks/new` | Display form to create a new task |
| `POST` | `/tasks` | Validate and insert new task into PostgreSQL |
| `GET` | `/tasks/:id/edit` | Display edit task form *(Bonus)* |
| `POST` | `/tasks/:id/edit` | Update task in PostgreSQL *(Bonus)* |
| `POST` | `/tasks/:id/delete` | Delete task by ID from PostgreSQL |

## Matrix Classification Logic

The following code is used by the `GET /` and `GET /tasks` route in `server.js`. It reads the task rows returned by PostgreSQL and creates the four lists sent to the EJS template.

```js
const matrix = {
  q1_do: allTasks.filter(t => t.is_urgent && t.is_important),
  q2_schedule: allTasks.filter(t => !t.is_urgent && t.is_important),
  q3_delegate: allTasks.filter(t => t.is_urgent && !t.is_important),
  q4_eliminate: allTasks.filter(t => !t.is_urgent && !t.is_important),
};
```

For example, a task marked urgent and important appears in Q1, while a task with neither flag appears in Q4. This keeps the classification on the server and lets the view render a clear four-quadrant board.

## Task Creation Logic

The create route verifies that a title is present and inserts the task using parameterized SQL values. Parameterized queries keep form data separate from the SQL statement.

```js
if (!title || !title.trim()) {
  return res.status(400).render('new', {
    error: 'Task title is required and cannot be empty.',
    formData: req.body,
  });
}

await db.query(insertQuery, [
  title.trim(), description ? description.trim() : '',
  isUrgentBool, isImportantBool, dueDateVal, categoryVal,
]);
```

## MongoDB Database (MongoDB Compass)

The application uses MongoDB to store and manage task records. MongoDB Compass is used to view and verify the stored documents.

### Database Structure

- **Database Name:** `todo_lab`
- **Collection Name:** `tasks`

### Task Document Structure

| Field | Data Type | Description |
|---|---|---|
| `_id` | ObjectId | Unique task identifier |
| `title` | String | Name of the task |
| `description` | String | Task details |
| `isUrgent` | Boolean | Indicates whether the task is urgent |
| `isImportant` | Boolean | Indicates whether the task is important |
| `createdAt` | Date | Task creation timestamp |

### Sample MongoDB Documents

**Document 1:**

    {
      "title": "walking",
      "description": "at 5 am",
      "isUrgent": true,
      "isImportant": true,
      "createdAt": "2026-09-29T07:16:43.494Z"
    }

**Document 2:**

    {
      "title": "sleep",
      "description": "abc",
      "isUrgent": true,
      "isImportant": true,
      "createdAt": "2026-09-29T08:58:10.577Z"
    }

### Database Verification

MongoDB Compass confirms that both task documents are successfully stored in the `todo_lab` database under the `tasks` collection.

Both tasks have:
- `isUrgent: true`
- `isImportant: true`

Therefore, both tasks are classified under **Q1: DO FIRST** in the Eisenhower Matrix.

### Database Operations

The application supports the following database operations:

- **Create:** Insert new tasks into MongoDB.
- **Read:** Retrieve saved tasks from the database.
- **Update:** Modify existing task details.
- **Delete:** Remove tasks from the database.

<img width="1495" height="541" alt="image" src="https://github.com/user-attachments/assets/c08d22d7-c97e-42f1-b496-a89fa9fb224b" />


## Output

<img width="905" height="508" alt="image" src="https://github.com/user-attachments/assets/f12b2e17-1935-4313-83ef-8171ae36c267" />


## Project Structure

```
├── .env                  # Environment configuration
├── .env.example          # Sample environment configuration
├── db.js                 # PostgreSQL connection pool & table initializer
├── package.json          # Project metadata and dependencies
├── public/
│   └── css/
│       └── style.css     # CSS Grid matrix styling & design system
├── README.md             # Documentation and instructions
├── server.js             # Express server and route handlers
└── views/
    ├── edit.ejs          # Edit task view
    ├── error.ejs         # Error display view
    ├── index.ejs         # Eisenhower Matrix 4-quadrant view
    ├── new.ejs           # Add new task view
    └── partials/
        ├── footer.ejs    # Shared footer component
        └── header.ejs    # Shared header & navigation component
```

---

## How to Make It (Step by Step)
1. Create `Lab/Lab-Evaluation-01/` and initialize `package.json` with `express`, `ejs`, `pg`, and `dotenv`.
2. Create `.env.example` (and local `.env`) with `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE`, and `PORT`.
3. In `db.js`, configure a PostgreSQL `Pool` and write `initDB()` to run `CREATE TABLE IF NOT EXISTS tasks (...)`.
4. In `server.js`, set EJS as the view engine, configure static files (`public/`) and URL-encoded/JSON body parsers, and implement CRUD routes (`/`, `/tasks`, `/tasks/new`, `POST /tasks`, `/tasks/:id/edit`, `POST /tasks/:id/delete`) plus Eisenhower quadrant grouping (`q1_do`, `q2_schedule`, `q3_delegate`, `q4_eliminate`).
5. Build `views/` (`index.ejs`, `new.ejs`, `edit.ejs`, `error.ejs`, and `partials/`) and style the 4-quadrant CSS Grid in `public/css/style.css`.

## How to Do / Run It (Step by Step)
1. Start PostgreSQL locally and copy `.env.example` to `.env` with your PostgreSQL credentials.
2. Install dependencies and start the server:
   ```bash
   cd Lab/Lab-Evaluation-01
   npm install
   npm start
   ```
3. Open `http://localhost:3000/` in your browser.
4. Click **Add Task**, fill in title, description, urgency/importance checkboxes, due date, and category, and submit to see it placed in its Eisenhower quadrant.
5. Test category filtering, keyword search, editing, and deleting tasks.

