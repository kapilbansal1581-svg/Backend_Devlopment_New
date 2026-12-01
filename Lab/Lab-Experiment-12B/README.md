# Lab Experiment 12B: Cookies and Session Management

## Objective and problem
Demonstrate cookie lifecycle and session state, including a simple login/logout flow.

## Concepts and tools
Node.js, Express.js, `cookie-parser`, `express-session`, cookies, sessions, URL-encoded forms, redirects. `package.json` and lockfile declare dependencies.

## Files
- `server.js` — login/logout, session username, sample theme cookie.
- `cookie-example.js` — set/get/delete routes.
- `session-example.js` — visit count and destroy route.
- `package.json`, `package-lock.json`, `index.html`, `report.md`, `screenshots/` — support files.

## Setup and run
Run `npm install`, then `npm start` in this folder and open `http://localhost:3000`. Standalone examples run with `node cookie-example.js` or `node session-example.js`; all use port 3000, so run one at a time.

## Routes and expected output
Main app: GET `/`, POST `/login`, GET `/logout`. Cookie demo: GET `/set-cookie`, `/get-cookie`, `/delete-cookie`. Session demo: GET `/` increments visits and GET `/destroy` clears session. A browser retaining cookies can observe the state changes.

## Testing and observations
Screenshots for these flows are present, but no automated tests or fresh execution were performed for this documentation update. The main app uses a hard-coded session secret and default in-memory store; it is a teaching demo, not production authentication.

## How to Make It (Step by Step)
1. Initialize `Lab/Lab-Experiment-12B/` with `npm init -y` and install dependencies:
   ```bash
   npm install express cookie-parser express-session
   ```
2. Create `cookie-example.js` using `cookie-parser` to implement `/set-cookie`, `/get-cookie`, and `/delete-cookie` (`res.cookie`, `req.cookies`, `res.clearCookie`).
3. Create `session-example.js` using `express-session` to track `req.session.views` on `/` and call `req.session.destroy()` on `/destroy`.
4. Create `server.js` combining `cookie-parser`, `express-session`, and `express.urlencoded({ extended: true })` to render a login form on `GET /`, store `req.session.username` on `POST /login`, and clear the session on `GET /logout`.

## How to Do / Run It (Step by Step)
1. Install dependencies in `Lab/Lab-Experiment-12B/`:
   ```bash
   cd Lab/Lab-Experiment-12B
   npm install
   ```
2. Start one demo at a time (all listen on port `3000`):
   - Main login/session app: `npm start` → open `http://localhost:3000/`, log in, refresh, then click **Logout**.
   - Cookie demo: `node cookie-example.js` → visit `/set-cookie`, `/get-cookie`, and `/delete-cookie`.
   - Session counter demo: `node session-example.js` → refresh `/` multiple times, then visit `/destroy`.
3. Inspect browser DevTools → **Application** → **Cookies** to observe cookie and `connect.sid` session updates.

## Code Snippet
Excerpt from `server.js` showing session login and `httpOnly` cookie setup:

```javascript
app.post('/login', (req, res) => {
    const { username } = req.body;
    req.session.username = username;
    res.cookie('theme', 'dark', { maxAge: 900000, httpOnly: true });
    res.redirect('/');
});

app.get('/logout', (req, res) => {
    req.session.destroy(() => {
        res.clearCookie('connect.sid');
        res.redirect('/');
    });
});
```


