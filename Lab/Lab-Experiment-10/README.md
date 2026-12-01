# Experiment 10: Programs to Familiarize jQuery

**Course:** Backend Development Laboratory (CSFS3008P)  
**Author:** Kapil Bansal  
**SAP ID:** 590013479  

---

## 1. Objective
To familiarize with **jQuery** syntax, selectors, DOM manipulation methods, visual animations, and asynchronous data exchange via jQuery AJAX utilities.

---

## 2. Implemented Programs

### Program 1: jQuery DOM Manipulation, Selectors & Visual Effects
- **Selectors:** ID, class, and element selectors (`$("#targetBox")`, `$(".card")`).
- **Class & Style Manipulation:** `.toggleClass()`, `.removeClass()`, `.css()`.
- **Content & Structure:** `.text()`, `.html()`, `.append()`, `.empty()`.
- **Animations / Effects:** `.fadeToggle()`, `.slideToggle()`, `.show()`.

  <img width="1282" height="565" alt="image" src="https://github.com/user-attachments/assets/bf7d957f-8fc5-4c9d-91b3-6a4bfb3e76a2" />

### Program 2: jQuery AJAX Asynchronous Data Retrieval
- **Core AJAX:** `$.ajax()` with `method: "GET"`, `dataType: "json"`, `success`, and `error` callbacks.
- **Shorthand Utility:** `$.getJSON()` with `.done()` and `.fail()` promises.
- **Error Handling:** Graceful HTTP 404 / network fault interception and user feedback display.

---

## 3. Directory Structure

```
Lab-Experiment-10/
├── index.html          # Dual-card presentation for both jQuery programs
├── style.css           # Styling for interactive controls and table
├── app.js              # Complete jQuery implementation for Program 1 & Program 2
├── students.json       # Mock JSON data source
└── README.md           # Experiment documentation
```

---

## 4. How to Run
Open `index.html` in a web browser using VS Code Live Server.
- Click Program 1 controls to test dynamic effects and DOM mutation.
- Click Program 2 buttons to trigger `$.ajax()` and `$.getJSON()` asynchronous data queries.

<img width="876" height="430" alt="image" src="https://github.com/user-attachments/assets/534a2d15-75d2-4d14-9216-134ff2a66273" />

## 5. jQuery AJAX Snippet

The application uses jQuery's JSON helper to retrieve the student data asynchronously.

```javascript
$.getJSON('students.json')
  .done((data) => {
    renderStudents(data.students);
  })
  .fail(() => {
    $('#ajaxStatus').text('Unable to load student data.');
  });
```

Source file: `Lab/Lab-Experiment-10/app.js`




## 6. Expected Output

Program 1 changes page content, classes, and effects when its controls are selected. Program 2 fetches the local student JSON file and displays the returned information, or shows an error message if the request fails.

<img width="1788" height="897" alt="image" src="https://github.com/user-attachments/assets/9de0c636-ed10-4fe1-bea2-03b464f26fb8" />

<img width="1782" height="945" alt="image" src="https://github.com/user-attachments/assets/4a5bf228-27fd-45eb-99e9-c8020434e476" />

<img width="1793" height="916" alt="image" src="https://github.com/user-attachments/assets/8cc98c39-95fb-4041-a838-ece27b96f055" />


## 7. How to Make It (Step by Step)
1. Create `Lab/Lab-Experiment-10/` with `index.html`, `style.css`, `app.js`, and `students.json`.
2. Include the jQuery CDN `<script>` tag in `index.html` before `app.js`, and build two cards: one for DOM manipulation/effects and one for AJAX retrieval.
3. In `app.js`, wrap logic in `$(document).ready(...)` (or `$(function () { ... })`).
4. Implement Program 1 handlers using `.toggleClass()`, `.css()`, `.text()`, `.html()`, `.append()`, `.empty()`, `.fadeToggle()`, `.slideToggle()`, and `.show()`.
5. Implement Program 2 handlers using both `$.ajax({ url: 'students.json', method: 'GET', dataType: 'json', ... })` and `$.getJSON('students.json').done(...).fail(...)` to populate the student table and handle errors.

## 8. How to Do / Run It (Step by Step)
1. Start a local static web server in `Lab/Lab-Experiment-10/` (required for AJAX requests):
   ```bash
   cd Lab/Lab-Experiment-10
   python3 -m http.server 5500
   ```
   *(Or launch `index.html` with VS Code **Live Server**.)*
2. Visit `http://127.0.0.1:5500/` in your browser.
3. Click the **Program 1** buttons to observe DOM text/HTML updates, class toggles, and fade/slide animations.
4. Click the **Program 2** buttons to trigger `$.ajax()` and `$.getJSON()` and view the fetched student table in the UI and Network tab.

## 9. Learning Outcome

This lab uses jQuery selectors, chained methods, effects, animations, callbacks, and AJAX helpers for client-side development.
