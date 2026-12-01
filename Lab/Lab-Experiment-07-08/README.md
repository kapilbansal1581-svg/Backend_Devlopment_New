# Experiment 07 & 08: ES6, DOM Manipulation, and Event Handling

## Objective and problem
Create an interactive browser to-do list that can add non-empty tasks, toggle completion, and delete tasks.

## Concepts and tools
Modern JavaScript classes, arrow functions, destructuring, spread syntax, DOM rendering, click/keyboard events, event delegation, HTML, and embedded CSS. No server or external package is present.

## Files
- `index.html` — controls, styles, and `app.js` reference.
- `app.js` — in-memory state, rendering, and event handlers.
- `report.md` — experiment report.

## Setup, run, and testing
Open `index.html` in a modern browser. Add a task with the button or Enter, click its text to toggle it, or click Delete. No automated tests are present and no browser execution was performed for this documentation update.

## Expected result and observations
Tasks render in a list; completed items receive line-through styling. Blank input is ignored. Tasks are not persisted across reloads. The existing topic README lists broader concepts than this app implements; promises/modules are not demonstrated in the inspected files.

## How to Make It (Step by Step)
1. Create `Lab/Lab-Experiment-07-08/` with `index.html` and `app.js`.
2. In `index.html`, create an `<input id="taskInput">`, an `<button id="addBtn">`, and a `<ul id="taskList">` container, add CSS styling including a `.done` class for completed tasks, and load `app.js`.
3. In `app.js`, define an ES6 `Task` class (`id`, `title`, `completed`), an in-memory `tasks` array, and arrow functions using destructuring and spread syntax.
4. Implement `renderTasks()` to clear `#taskList` and rebuild `<li>` elements with `data-id`, task text `<span>`, and a Delete button.
5. Attach click and `Enter` key listeners to add non-empty tasks, and attach a delegated click listener on `#taskList` to toggle completion or delete tasks using `data-id`.

## How to Do / Run It (Step by Step)
1. Open `Lab/Lab-Experiment-07-08/index.html` in a web browser.
2. Type a task title in the input box and click **Add** (or press `Enter`).
3. Click on a task's text to toggle its completed (`.done`) state.
4. Click **Delete** next to any task to remove it from the list.
5. Refresh the page to verify that in-memory state resets on reload.

## Code Snippet
Excerpt from `app.js` showing the ES6 `Task` class and delegated toggle/delete listener:

```javascript
class Task {
    constructor(title) {
        this.id = Date.now();
        this.title = title;
        this.completed = false;
    }
}

list.addEventListener("click", (event) => {
    const li = event.target.closest("li");
    if (!li) return;
    const id = Number(li.dataset.id);
    if (event.target.classList.contains("delete-btn")) {
        tasks = tasks.filter(task => task.id !== id);
    } else {
        tasks = tasks.map(task =>
            task.id === id ? { ...task, completed: !task.completed } : task
        );
    }
    renderTasks();
});
```


