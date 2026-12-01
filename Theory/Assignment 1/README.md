# Assignment 1: Notes / Todo App

**Course:** Backend Development  
**Author:** Kapil Bansal  
**SAP ID:** 590013479

## Overview

A browser-based Notes / Todo application built with HTML, CSS, and vanilla JavaScript that stores notes persistently in `localStorage`.

## Features

- Add new notes
- Mark notes as completed or pending
- Edit existing notes
- Delete individual notes
- Persist all notes across browser refreshes with `localStorage`

## Files

- `notes_app.html` — complete Notes / Todo application.
- `report.md` — written assignment report.

## How to Run

Open `notes_app.html` in any modern web browser.

## How to Make It (Step by Step)
1. Create `Theory/Assignment 1/` and create `notes_app.html` with HTML structure, CSS styles, and `<script>` logic in one self-contained file.
2. Build the input area (`#noteInput`, Add button) and notes list container (`#notesList`).
3. Implement helper functions to load and save the notes array in `localStorage` using `JSON.parse()` and `JSON.stringify()`.
4. Add handlers to create a note, toggle completed state, edit existing note text, and delete a note, calling `renderNotes()` after each change.

## How to Do / Run It (Step by Step)
1. Open `Theory/Assignment 1/notes_app.html` in any modern web browser.
2. Type a note and click **Add** to save it.
3. Edit, mark complete, or delete notes and verify changes persist after refreshing the browser tab (`localStorage`).

## Code Snippet
Excerpt from `notes_app.html` showing `localStorage` persistence and note creation:

```javascript
function getNotes() {
    const raw = localStorage.getItem("notes");
    return raw ? JSON.parse(raw) : [];
}

function saveNotes(notes) {
    localStorage.setItem("notes", JSON.stringify(notes));
}

function addNote(text) {
    text = text.trim();
    if (!text) return;
    const notes = getNotes();
    notes.push({ id: Date.now(), text: text, completed: false, createdAt: new Date().toISOString() });
    saveNotes(notes);
    renderNotes();
}
```


