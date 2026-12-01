# Experiment 09: Programs Using AJAX with HTML, XML, and JSON Data

**Course:** Backend Development Laboratory (CSFS3008P)  
**Author:** Kapil Bansal  
**SAP ID:** 590013479  

---

## 1. Objective
To understand and implement **Asynchronous JavaScript and XML (AJAX)** using modern JavaScript (`fetch`, `async`/`await`), and demonstrate dynamic data exchange with:
- **JSON** (`students.json` with `response.json()`)
- **XML** (`students.xml` with `response.text()` and `DOMParser`)
- **HTML fragments** (`notice.html` dynamically injected into the DOM)

---

## 2. Directory Structure

```
Lab-Experiment-09/
├── index.html          # Web interface for AJAX operations
├── style.css           # Modern stylesheet
├── app.js              # Fetch API request logic and DOM manipulation
├── students.json       # JSON data interchange format
├── students.xml        # Hierarchical XML data source
├── notice.html         # Asynchronous HTML snippet
└── README.md           # Experiment documentation
```

---

## 3. How to Run
Run via a local HTTP web server (e.g., Live Server in VS Code):
1. Right-click `index.html` > **Open with Live Server**.
2. Click **Fetch JSON Students** to parse and display structured student JSON.
3. Click **Fetch XML Students** to retrieve XML and parse nodes via `DOMParser`.
4. Click **Fetch HTML Notice** to demonstrate asynchronous partial HTML page updates.
5. Inspect the Network tab in DevTools (**F12**) to observe HTTP status codes, response headers, and payloads.

## 4. Implementation Snippet

`app.js` uses `fetch()` and then sends the parsed JSON data to the rendering function.

```javascript
const response = await fetch("students.json");
if (!response.ok) throw new Error(`HTTP error: ${response.status}`);

const data = await response.json();
displayStudents(data.students, "JSON");
```

Source file: `Lab/Lab-Experiment-09/app.js`

## 5. Expected Output

The browser shows a student table after a JSON or XML request is completed. Selecting the HTML option replaces the table area with the fetched notice fragment. The status message identifies whether JSON, XML, or HTML was loaded.

<img width="1768" height="880" alt="image" src="https://github.com/user-attachments/assets/8f6c67fa-a211-435e-a2a4-32944453e51d" />

<img width="1250" height="807" alt="image" src="https://github.com/user-attachments/assets/067fad8f-1635-4ff1-87ed-d6ac3737a9a0" />

<img width="1768" height="810" alt="image" src="https://github.com/user-attachments/assets/573c5b65-50a2-45ea-8de4-9b1db844008b" />

## 6. How to Make It (Step by Step)
1. Create `Lab/Lab-Experiment-09/` containing `index.html`, `style.css`, `app.js`, `students.json`, `students.xml`, and `notice.html`.
2. Build `students.json` with a `students` array and `students.xml` with matching `<student>` nodes; create `notice.html` as an HTML fragment.
3. In `index.html`, add three trigger buttons (**Fetch JSON Students**, **Fetch XML Students**, **Fetch HTML Notice**), a status banner, and an output container, then link `style.css` and `app.js`.
4. In `app.js`, write `async`/`await` handlers using `fetch()`:
   - Parse JSON via `await response.json()` and render a student table.
   - Parse XML via `await response.text()` and `new DOMParser().parseFromString(xmlText, "application/xml")`, extract fields with `querySelector`, and render the table.
   - Load `notice.html` via `await response.text()` and inject it into the output container.
5. Check `response.ok` in each handler and display clear loading/error messages on failure.

## 7. How to Do / Run It (Step by Step)
1. Start a local HTTP server from `Lab/Lab-Experiment-09/` (browser `fetch()` blocks `file://` URLs):
   ```bash
   cd Lab/Lab-Experiment-09
   python3 -m http.server 5500
   ```
   *(Or open `index.html` using VS Code **Live Server**.)*
2. Open `http://127.0.0.1:5500/` in your browser.
3. Click **Fetch JSON Students**, **Fetch XML Students**, and **Fetch HTML Notice** one by one.
4. Open DevTools (`F12`) → **Network** tab to inspect each XHR/Fetch request, HTTP status `200`, and response payload.

## 8. Learning Outcome

This experiment demonstrates asynchronous browser requests, response validation, JSON parsing, XML parsing with `DOMParser`, and dynamic DOM updates without reloading the page.
