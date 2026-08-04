# Learning Management System (LMS)

A single-page Learning Management System built with plain HTML, CSS, and JavaScript. Supports three user roles — **Admin**, **Teacher**, and **Student** — with course creation, assignments, quizzes, submissions, and grading, all persisted locally in the browser.

🔗 **Live demo:** [learning-management-system-ashy-xi.vercel.app](https://learning-management-system-ashy-xi.vercel.app/)
👤 **GitHub:** [aneesatariq-1](https://github.com/aneesatariq-1)

---

## ✨ Features

### 🔑 Authentication & Roles
- Register as a **Student** (instant access) or **Teacher** (requires admin approval)
- Role-based login (Admin / Teacher / Student)
- Default admin account: `admin` / `admin`

### 🛡️ Admin
- Approve pending teacher registrations
- View and manage all users (delete accounts)
- View and delete any course across the platform

### 👨‍🏫 Teacher
- Create and manage their own courses
- Add assignments and quizzes to a course
- View enrolled student count per course
- Review and grade student submissions (A–F scale) with feedback
- Can only access/manage courses they own

### 🎓 Student
- Browse and enroll in available courses
- View course assignments and quizzes
- Submit assignments and take quizzes
- See grades and instructor feedback once graded

## 🛠️ Built With

- HTML5
- CSS3 (no framework — custom styles, gradient UI)
- Vanilla JavaScript (no build step, no dependencies)
- Browser `localStorage` for data persistence

## 📂 Project Structure

```
Software-Engeenring/
└── index.html   # entire app: markup, styles, and logic in one file
```

## 🚀 Getting Started

No build tools or installation required — it's a static HTML file.

```bash
git clone https://github.com/aneesatariq-1/Software-Engeenring.git
cd Software-Engeenring
```

Then simply open `index.html` in your browser, or serve it locally:

```bash
# Python
python -m http.server 5500

# or Node
npx serve .
```

Visit `http://localhost:5500` (or whichever port your server uses).

## 📊 Grading Scale

| Grade | Score |
|-------|-------|
| A | 100% |
| B | 80% |
| C | 60% |
| D | 40% |
| F | < 40% |

## ⚠️ Notes

- All data (users, courses, assignments, quizzes, submissions) is stored in the browser's `localStorage` — clearing browser data will reset the app.
- This is a front-end-only demo; there is no real backend, database, or password hashing, so it should not be used to store real user credentials or sensitive data.

## 📋 Project Management

This project's development was tracked using **Jira**.

---

© 2026 Aneesa Tariq. All rights reserved.
