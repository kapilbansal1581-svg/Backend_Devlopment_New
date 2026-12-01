# Experiment 11: Interactive Website Using HTML, CSS, JavaScript, and AJAX

**Course:** Backend Development Laboratory (CSFS3008P)  
**Course Outcomes:** CO2, CO3  
**Author:** Kapil Bansal  
**SAP ID:** 590013479  

---

## 1. Objective
To design and build an interactive web portal using **HTML5, CSS3, JavaScript (ES6+), and AJAX** demonstrating:
1. Dynamic, asynchronous data consumption from both **JSON** and **XML** sources.
2. In-memory live search and multi-attribute filtering without full-page reloads.
3. Separation of presentation, application logic, and data layers.
4. On-demand course catalog fetching and responsive user interface design.

---

## 2. Directory Structure

```
Lab-Experiment-11/
├── index.html          # Interactive Academic Portal dashboard
├── style.css           # Responsive modern CSS layout and styling
├── app.js              # State management, AJAX Fetch requests, filtering and rendering
├── students.json       # JSON data source for students
├── students.xml        # XML data source for students
├── courses.json        # Course catalog data source
└── README.md           # Experiment documentation
```

---

## 3. Key Features
- **Dual Data Source Toggle:** Switch between JSON and XML endpoints with live status indicators.
- **Instant Search & Filter:** Filter by student name, ID, email, or department dropdown.
- **Computed Dashboard Metrics:** Real-time calculation of total students, average GPA, and active enrollment count.
- **Tabbed Navigation:** Seamless switching between Student Directory, Courses Catalog, and Architecture documentation.

---

## 4. How to Run
1. Open this directory in VS Code.
2. Launch `index.html` via **Live Server**.
3. Use the search bar, department filter, and data source toggle buttons to explore live AJAX requests.

## 5. Implementation Snippet

The portal recalculates the visible rows whenever the search field or selected course changes.

```javascript
const filtered = allStudents.filter(s => {
  const matchesQuery = s.name.toLowerCase().includes(query) ||
    String(s.id).includes(query) || s.email.toLowerCase().includes(query);
  const matchesCourse = course === "ALL" || s.course === course;
  return matchesQuery && matchesCourse;
});

renderTable(filtered);
updateStats(filtered);
```

Source file: `Lab/Lab-Experiment-11/app.js`

## 6. Expected Output

The portal displays student records and dashboard metrics. Typing in the search field or selecting a course immediately updates the visible list and statistics. Switching the data source loads the equivalent JSON or XML records asynchronously.

## 7. How to Make It (Step by Step)
1. Create `Lab/Lab-Experiment-11/` containing `index.html`, `style.css`, `app.js`, `students.json`, `students.xml`, and `courses.json`.
2. Build `index.html` with tabbed sections (**Students Directory**, **Courses Catalog**, **About & Architecture**), JSON/XML source toggle buttons, stats cards, search input, department `<select>` filter, and a results table.
3. Style the navbar, stat cards, filters, and responsive table/grid in `style.css`.
4. In `app.js`, maintain `allStudents` state, implement `fetch` loaders for both JSON and XML (`DOMParser`), and load `courses.json` on demand for the Courses tab.
5. Implement `filterAndRender()` to filter by search query and selected department, rebuild table rows, and recompute Total Records, Average GPA, and Active Enrollments.

## 8. How to Do / Run It (Step by Step)
1. Serve `Lab/Lab-Experiment-11/` over HTTP:
   ```bash
   cd Lab/Lab-Experiment-11
   python3 -m http.server 5500
   ```
   *(Or open `index.html` with VS Code **Live Server**.)*
2. Open `http://127.0.0.1:5500/` in your browser.
3. Toggle **JSON** and **XML** data sources and verify the status indicator and loaded student records.
4. Type into the search box or pick a department from the dropdown to filter students live and observe the stats update.
5. Switch to the **Courses Catalog** tab and click **Refresh Courses** to fetch `courses.json`.

## 9. Learning Outcome

The work combines Fetch API requests, client-side filtering, tab navigation, DOM rendering, and computed dashboard values in one responsive interface.
