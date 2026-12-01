# Experiment 1: HTML5 Elements Showcase

## Objective and problem
Create a static page that demonstrates semantic HTML5 structure and common content, navigation, media, table, list, and form elements.

## Concepts and tools
HTML5 semantic elements (`header`, `nav`, `main`, `section`, `article`, `figure`, `footer`), text formatting, lists, tables, in-page anchors, and typed form controls. No framework, server, or package dependency is used.

## Files
- `index.html` — showcase page and all examples.
- `screenshot1.png`, `screenshot2.png` — existing output images.
- `report.md` — experiment report.

## Setup, run, and testing
Open `index.html` in a browser. Use the navigation links to move between sections and inspect the form. Two screenshots exist, but no automated test or fresh browser execution was performed for this documentation update.

## Expected result and observations
A static showcase page renders in the browser. Form controls demonstrate browser-side markup/validation only; the page does not submit to a backend.

## How to Make It (Step by Step)
1. Create the experiment folder `Lab/Lab-Experiment-1/` and create `index.html`.
2. Add the HTML5 document boilerplate (`<!DOCTYPE html>`, `<html>`, `<head>` with `<meta charset="UTF-8">` and viewport meta tags, and `<title>`).
3. Build a semantic layout using `<header>`, `<nav>` with in-page anchor links (`#about`, `#lists`, `#table`, `#media`, `#form`), `<main>`, `<section>`, `<article>`, and `<footer>`.
4. Add text formatting examples (`<strong>`, `<em>`, `<mark>`, `<code>`), unordered/ordered/description lists (`<ul>`, `<ol>`, `<dl>`), and a structured `<table>` with `<thead>` and `<tbody>`.
5. Add `<figure>`/`<figcaption>` media elements and a `<form>` using typed inputs (`text`, `email`, `number`, `date`, `select`) with HTML5 validation attributes (`required`, `min`, `max`).

## How to Do / Run It (Step by Step)
1. Navigate to `Lab/Lab-Experiment-1/`.
2. Open `index.html` directly in any web browser (or via VS Code **Live Server**).
3. Click the navigation bar links (`About`, `Lists`, `Table`, `Media`, `Form`) to jump across sections.
4. Test the HTML5 form inputs by submitting empty/invalid values to observe built-in browser validation, then submit valid sample entries.

## Code Snippet
Excerpt from `index.html` showing semantic navigation and validated HTML5 form controls:

```html
<nav>
    <a href="#about">About</a> |
    <a href="#lists">Lists</a> |
    <a href="#table">Table</a> |
    <a href="#media">Media</a> |
    <a href="#form">Form</a>
</nav>

<label for="name">Name:</label><br>
<input type="text" id="name" name="name" placeholder="Enter your name" required>

<label for="age">Age:</label><br>
<input type="number" id="age" name="age" min="1" max="100">
```


