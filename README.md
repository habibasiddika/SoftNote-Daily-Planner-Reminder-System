# SoftNote

SoftNote is a study planner, exam tracker, and reminder web app I built using Core Java. I wanted to build a complete full-stack web application without using frameworks like Spring Boot, so the backend runs directly on Java's built-in `HttpServer` with custom routing, JDBC database queries, and vanilla HTML/CSS/JS on the frontend.

## What It Does

- **Study Planner & Rescheduler:** Generates daily study plans based on chapter difficulty and automatically adjusts schedules if you miss a session.
- **Exams & Progress:** Lets you track upcoming exams with countdowns, log study sessions, take online practice exams, and check progress reports.
- **Reminders & Push Notifications:** Runs a background reminder service that sends alerts via email (Gmail SMTP / Brevo) and browser Web Push notifications.
- **Admin & Auth:** Includes user registration, login, password reset, and an admin panel to manage courses and system data.

## Folder Overview

- `backend/api` – HTTP server setup (`ApiServer.java`) and route handlers.
- `backend/scheduler` – Study plan generation and rescheduling logic.
- `backend/reminder` – Background reminder service, email senders, and Web Push setup.
- `backend/db` – JDBC connection and DAO classes for database operations.
- `backend/model` & `service` – Data models and authentication logic.
- `backend/test` – Tests for scheduling, reminders, exams, and admin routes.
- `frontend` – HTML pages, CSS, JavaScript files, and the service worker (`sw.js`).
- `database` – SQL schema and migration files.
- `config` – Example `.properties` files for database and email/push keys.
- `lib` – External `.jar` dependencies (Gson, Jakarta Mail, Web-Push, etc.).

## How to Run Locally

1. **Clone the repo:**
   ```bash
   git clone https://github.com
   ```
2. **Set up the database:**
   Run `database/schema.sql` and the other `.sql` migration files in your database.
3. **Add your config:**
   Rename `database.example.properties` and `reminders.properties.example` inside the `config/` folder (remove `.example`) and put in your database and email/VAPID credentials.
4. **Start the server:**
   Add the `.jar` files from `lib/` to your classpath, then compile and run `backend/api/ApiServer.java`.
