# StudyFlow — Study Planner

StudyFlow is a responsive, single-page study planner that helps students organize assignments and revision tasks by subject, due date, and priority. It was generated in Google AI Studio as a standalone web app using plain HTML, CSS, and JavaScript.

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript
- Browser localStorage for persistent task data

## Features

- Create, view, edit, and delete study tasks
- Record a task title, subject, due date, priority, and optional notes
- Mark tasks complete or pending
- Search by task title or subject
- Filter tasks by all, pending, or completed
- Sort tasks by due date or priority
- View total, pending, completed, and overdue counts with a progress indicator
- Start with editable example tasks; data remains saved in the current browser
- Responsive, accessible layout with form validation and a delete confirmation

## Run the application

1. Download or clone this repository.
2. Open index.html directly in a modern web browser. No build tools, server, account, or external libraries are required.

## Project files

- `index.html` — the complete application (markup, styles, and JavaScript)
- `GENERATION_PROMPT.md` — the prompt used in Google AI Studio

Tasks are stored in localStorage in the browser where the app is opened. They do not sync between devices or browsers.
