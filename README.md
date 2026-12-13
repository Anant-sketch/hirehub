# HireHub

**A full-stack MVC job and internship portal built with Node.js, Express, MySQL, and EJS.**

👉 **Live Demo (Render):** [hirehub-portal-dt5l.onrender.com](https://hirehub-portal-dt5l.onrender.com)

---

## Problem Solved

Campus and early-career job boards often split applicant tracking, recruiter posting, and admin moderation across disconnected tools. HireHub unifies all three roles in a single server-rendered MVC application with role-based route guards, PDF resume uploads, and automated email status updates.

---

## Key Features

- **Role-Based Portals:**
  - **Applicants:** Browse and filter jobs/internships, upload PDF resumes via `multer`, and track application statuses.
  - **Recruiters:** Post job listings, review applicants, download uploaded resumes, and update application statuses (`Applied`, `Reviewed`, `Accepted`, `Rejected`).
  - **Admins:** Monitor users and postings and remove outdated accounts or listings.
- **Session Authentication:** Cookie-based sessions (`express-session`) with `bcryptjs` password hashing and role-checking middleware (`middleware/authMiddleware.js`).
- **Automated Email Alerts:** Sends status-change emails to applicants using `nodemailer`.

---

## Architecture

```mermaid
flowchart TD
    U["Browser (EJS Views + CSS)"] --> R["Express Router (auth, job, application, admin)"]
    R --> M["Auth & Role Middleware (express-session)"]
    M --> C["MVC Controllers"]
    C --> DB["MySQL 8.0 Pool (mysql2)"]
    C --> UP["Multer PDF Resume Storage (/uploads)"]
    C --> EM["Nodemailer SMTP Alerts"]
```

---

## Tech Stack

- **Backend:** Node.js, Express.js (`express-session`, `bcryptjs`, `multer`, `nodemailer`)
- **Database:** MySQL (`mysql2` promise pool, `schema.sql`)
- **Frontend:** EJS templates, Vanilla CSS (`public/css/style.css`)
- **Deployment:** Render (`https://hirehub-portal-dt5l.onrender.com`)

---

## Key Technical Decisions

- **Server-side MVC with EJS:** Keeps routing, auth guards, and HTML rendering in one Express process without a separate SPA build step.
- **MySQL connection pooling (`config/db.js`):** Reuses connections across concurrent requests and exposes clear startup diagnostics if the database is unreachable.

---

## Setup & Environment Variables

1. **Create the MySQL schema:**
   ```bash
   mysql -u root -p < schema.sql
   ```
   *(Seeds sample accounts in `schema.sql` with password `password123` for `admin@hirehub.com`, `recruiter@hirehub.com`, and `applicant@hirehub.com`.)*

2. **Create `.env` from `.env.example`:**

   | Variable | Description | Example |
   | --- | --- | --- |
   | `PORT` | Express server port | `3000` |
   | `DB_HOST` | MySQL host | `127.0.0.1` |
   | `DB_USER` | MySQL username | `root` |
   | `DB_PASS` | MySQL password | `your_mysql_password` |
   | `DB_NAME` | MySQL database name | `hirehub_db` |
   | `SESSION_SECRET` | Secret for signing session cookies | `replace_with_a_long_random_secret` |
   | `EMAIL_HOST` | SMTP host for status emails | `smtp.gmail.com` |
   | `EMAIL_USER` | SMTP account email | `your_email@gmail.com` |
   | `EMAIL_PASS` | SMTP app password | `your_app_password` |

3. **Install dependencies & start:**
   ```bash
   npm install
   npm start
   ```
   Open `http://localhost:3000`.

---

## Screenshots

*Add screenshots of the Applicant Dashboard, Recruiter Applicant Roster, and Admin Panel in `docs/`.*
