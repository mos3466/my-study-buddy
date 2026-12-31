# My Study Buddy

A personal study-planning website built with HTML, CSS, and JavaScript. The interface is in Arabic and is designed to help students organize their academic tasks and study schedule.

## Features

- Dashboard with upcoming dates, tasks, and study statistics.
- Add, edit, and delete exams, quizzes, and assignments.
- Add and manage courses.
- Monthly calendar.
- Checkable tasks and progress tracking.
- Suggested study plans based on exam dates and an approximate number of chapters.
- A rule-based demo chat that can recognize ISO-formatted dates and ask for confirmation before saving. It is not a real AI assistant.
- Local data storage using the browser's `localStorage`.
- In-site reminders when the website is opened. Background or external browser notifications are not included.

## Technologies

- HTML
- CSS
- JavaScript
- Browser `localStorage`

## Run Locally

1. Download or clone this repository.
2. Open the project folder.
3. Open `index.html` in a browser.

Alternatively, start a local server from the project folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Notes and Limitations

- The project uses sample data that can be reset from the settings.
- This version does not include a backend, user accounts, or cloud database.
- Data is stored in the current browser on the current device. Clearing the website's browser data may remove it.
- Dates entered in the demo chat should use the `YYYY-MM-DD` format.
