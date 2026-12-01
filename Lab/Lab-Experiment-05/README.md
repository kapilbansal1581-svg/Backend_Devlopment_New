# Experiment 5: JavaScript Fundamentals and Library Array

## Objective
Practice basic JavaScript data structures and operations, including a small in-memory book collection.

## Concepts and tools
JavaScript arrays, objects, functions, string methods, `push`, `find`, property access/update, and browser console output. No package manifest or external dependency is present.

## Files
- `index.html` — loads `script.js` only.
- `script.js` — array, object, and function examples.
- `script2.js` — string, array, and object operations (not loaded by the page).
- `library.js` — book array with `addBook` and `findBook` (not loaded by the page).
- `report.md` — experiment report.

## Setup, run, and testing
Open `index.html` in a browser and inspect developer tools. To see `script2.js` or `library.js` output, execute those files separately in a JavaScript runtime. No automated tests or fresh execution were performed for this documentation update.

## Expected result
The page logs fruits, a student object, and a greeting. Standalone scripts log their own demonstrations if separately executed. State is in memory only.

## How to Make It (Step by Step)
1. Create `Lab/Lab-Experiment-05/` and add `index.html` linking `<script src="script.js"></script>`.
2. In `script.js`, declare arrays (e.g., fruits), iterate/modify items, define a student object with properties, and write a greeting function.
3. In `script2.js`, practice string methods, array transformations, and object property access/updates.
4. In `library.js`, initialize an in-memory `library` array and implement `addBook(title, author)` using `Array.prototype.push` and `findBook(title)` using `Array.prototype.find`.
5. Call `addBook` and `findBook` with sample books and log results with `console.log`.

## How to Do / Run It (Step by Step)
1. Open `Lab/Lab-Experiment-05/index.html` in a web browser.
2. Open Browser Developer Tools (`F12` or `Cmd+Option+I` on macOS) and switch to the **Console** tab to inspect the output of `script.js`.
3. To run the standalone scripts directly from the terminal, execute:
   ```bash
   cd Lab/Lab-Experiment-05
   node script2.js
   node library.js
   ```
4. Inspect the printed library array, found book object, and `undefined` result for a missing book.

## Code Snippet
Excerpt from `library.js` demonstrating `push` and `find` on an in-memory book array:

```javascript
const library = [];
function addBook(title, author) {
    const book = { title: title, author: author };
    library.push(book);
}
function findBook(title) {
    return library.find(book => book.title === title);
}
addBook("The Alchemist", "Paulo Coelho");
console.log("Found Book:", findBook("The Alchemist"));
```


