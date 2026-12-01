# Express Project

**Course:** Backend Development  
**Author:** Kapil Bansal  
**SAP ID:** 590013479

A small Express.js server with a welcome route and a sample students API configured to listen on `0.0.0.0:3000`.

## Files

- `app.js` — Express application defining `/` and `/api/students`.
- `package.json`, `package-lock.json` — project dependencies (`express`, `nodemon`).

## Installation

From this directory, install the dependencies:

```bash
npm install
```

## Run the Server

Start the application with:

```bash
npm start
```

For development with automatic restarts, run:

```bash
npm run dev
```

The server listens on port `3000`. Open `http://localhost:3000`.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Returns `Hello! Express is running inside Docker.` |
| `GET` | `/api/students` | Returns a JSON list of sample students. |

Example:

```bash
curl http://localhost:3000/api/students
```

## How to Make It (Step by Step)

1. Create `Theory/express-project/` and run `npm init -y`.
2. Install dependencies: `npm install express` and `npm install --save-dev nodemon`.
3. Add `"start": "node app.js"` and `"dev": "nodemon app.js"` scripts to `package.json`.
4. In `app.js`, configure `GET /` and `GET /api/students`, and bind `app.listen(3000, "0.0.0.0", ...)` so the server is reachable inside Docker as well as locally.
5. Add `.gitignore` to exclude `node_modules/`.

## How to Do / Run It (Step by Step)

1. Open a terminal in `Theory/express-project/`.
2. Install dependencies with `npm install`.
3. Start the server with `npm start` (or `npm run dev` for auto-reload).
4. Open `http://localhost:3000/` and `http://localhost:3000/api/students` in a browser, or query with `curl http://localhost:3000/api/students`.

## Code Snippet

Contents of `app.js`:

```javascript
const express = require("express");
const app = express();
const PORT = 3000;

app.get("/", (req, res) => {
    res.send("Hello! Express is running inside Docker.");
});

app.get("/api/students", (req, res) => {
    res.json([
        { id: 1, name: "Rahul", course: "BCA" },
        { id: 2, name: "Amit", course: "MCA" }
    ]);
});

app.listen(PORT, "0.0.0.0", () => {
    console.log(`Server running on port ${PORT}`);
});
```


