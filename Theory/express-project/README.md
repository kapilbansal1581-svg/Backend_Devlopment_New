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
