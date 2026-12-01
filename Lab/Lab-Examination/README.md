# Lab Examination: My Notes

## Objective and problem
Create a browser-based notes app that lists, creates, and deletes MongoDB notes.

## Concepts and tools
Node.js, Express.js, MongoDB Node driver, MongoDB, EJS, forms, static CSS, URL-encoded body parsing, basic input validation, ObjectId deletion.

## Files
- `server.js` — database connection and list/create/delete routes.
- `views/index.ejs` — note form/list.
- `public/style.css` — stylesheet.
- `package.json`, `package-lock.json` — dependencies.
- `report.md` — lab report.

## Setup and run
Start MongoDB at `mongodb://127.0.0.1:27017`. From this directory run `npm install`, then `node server.js`; visit `http://localhost:3000`. Database is `notes_lab`, collection `notes`, port 3000.

## Routes and expected output
GET `/` renders notes or “No notes available.” POST `/notes` rejects blank title/content (400), otherwise inserts a note and redirects. POST `/notes/:id/delete` deletes by ObjectId and redirects.

## Testing and result
No app/database execution was performed during this documentation task. The configured npm test script is a placeholder that exits with an error, not an application test suite. Runtime requires local MongoDB. Invalid ObjectIds/database failures are not explicitly handled in route code.

## How to Make It (Step by Step)
1. Create `Lab/Lab-Examination/`, initialize `package.json`, and install `express`, `ejs`, and `mongodb`.
2. In `server.js`, configure `app.set("view engine", "ejs")`, `express.urlencoded({ extended: true })`, and `express.static("public")`.
3. Connect `MongoClient` to `mongodb://127.0.0.1:27017` and select the `notes_lab` database and `notes` collection.
4. Add routes: `GET /` to query and render all notes, `POST /notes` to validate non-empty `title`/`content` and insert a document, and `POST /notes/:id/delete` to delete by `new ObjectId(req.params.id)`.
5. Create `views/index.ejs` with the note creation form and note list, and style the layout in `public/style.css`.

## How to Do / Run It (Step by Step)
1. Start MongoDB locally on `mongodb://127.0.0.1:27017`.
2. Install dependencies and run the server:
   ```bash
   cd Lab/Lab-Examination
   npm install
   node server.js
   ```
3. Open `http://localhost:3000/` in your browser.
4. Add notes with title, content, and optional category, verify they appear after refresh, and delete notes using the Delete button.

## Code Snippet
Excerpt from `server.js` showing MongoDB note insertion and `ObjectId` deletion:

```javascript
app.post("/notes", async (req, res) => {
    const { title, content, category } = req.body;
    if (!title || !title.trim() || !content || !content.trim()) {
        return res.status(400).send("Title and content are required.");
    }
    await notesCollection.insertOne({
        title: title.trim(),
        content: content.trim(),
        category: category ? category.trim() : "",
        createdAt: new Date()
    });
    res.redirect("/");
});

app.post("/notes/:id/delete", async (req, res) => {
    await notesCollection.deleteOne({ _id: new ObjectId(req.params.id) });
    res.redirect("/");
});
```


