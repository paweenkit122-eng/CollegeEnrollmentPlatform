# 🎓 College Enrollment Platform

A **course enrollment & credit-planning web app** for university students: sign up,
browse the course catalogue, enrol in courses, track completed credits, and build a
study plan toward graduation.

> มหาวิทยาลัย — ระบบลงทะเบียนเรียนและวางแผนหน่วยกิต: สมัคร/ล็อกอิน, ดูรายวิชา, ลงทะเบียน,
> ติดตามหน่วยกิตที่เรียนจบ และวางแผนการเรียน

> **Team project** (3 people) for a university course. This is a cleaned, re-homed copy
> on my current GitHub account — build artifacts (`node_modules/`, `dist/`) were removed
> from history and my commits re-attributed to this account; **teammates' commits are
> preserved unchanged**. See [My role](#-my-role) and [Credits](#-credits).

---

## 🏗️ Architecture — polyglot persistence (two databases)

The most interesting design choice: the backend talks to **two databases at once**,
each for what it's good at.

```
                 ┌─────────────────────────┐
  React + Vite ──┤  Express + TypeScript    │
   (frontend)    │  (REST API, JWT auth)    │
                 └───────────┬─────────────┘
                 ┌───────────┴─────────────┐
                 ▼                         ▼
        ┌─────────────────┐      ┌────────────────────┐
        │  MySQL (Prisma) │      │  MongoDB (Mongoose)│
        │  relational core│      │  flexible documents│
        │  users / courses│      │  study plans /     │
        │  / enrollments  │      │  completed courses │
        └─────────────────┘      └────────────────────┘
```

- **MySQL via Prisma** — the relational core where constraints matter: `User`
  (with roles STUDENT / INSTRUCTOR / ADMIN, bcrypt-hashed passwords, soft-delete),
  `Course` (unique code, credits), and `Enrollment` (status NOT_STARTED → IN_PROGRESS →
  COMPLETED, grade, credits earned, with a **`UNIQUE(user, course)`** guard so a student
  can't enrol in the same course twice).
- **MongoDB via Mongoose** — the flexible, document-shaped data: a student's
  **StudyPlan** and **CompletedCourse** progress records.

---

## 🧰 Tech stack

| Area | Choice |
|------|--------|
| Frontend | **React 18 + Vite** |
| Backend | **Node.js + Express + TypeScript** |
| Relational DB | **MySQL 8** via **Prisma** (schema + migrations + seed) |
| Document DB | **MongoDB 6** via **Mongoose** |
| Auth | **JWT** (`jsonwebtoken`) + **bcrypt** password hashing |
| Validation | **Zod** |
| Infra | **Docker Compose** (api + mysql + mongo), wait-for-DB entrypoint |

Backend is layered: `routes → controllers → services → prisma/mongo`, with auth and
input-validation helpers in `utils/`.

---

## 🚀 Run it (Docker)

The whole stack — API, MySQL and MongoDB — comes up with one command:

```bash
docker compose up --build
```

The backend waits for both databases, runs `prisma migrate deploy` + `prisma db seed`,
then serves the API on **http://localhost:8080**.

Running the backend outside Docker instead:

```bash
cd backend
cp .env.example .env     # then edit values
npm install
npx prisma generate
npm run dev               # ts-node-dev, hot reload
```

Frontend:

```bash
cd frontend
npm install
npm run dev               # Vite dev server
```

---

## 📁 Project structure

```
CollegeEnrollmentPlatform/
├─ backend/
│  ├─ src/
│  │  ├─ config/        # mysql + mongo connections
│  │  ├─ controllers/   # request handlers
│  │  ├─ services/      # business logic
│  │  ├─ routes/        # courses, enrollments, users, register, studyPlan, summary…
│  │  ├─ models/        # Mongoose models (StudyPlan, CompletedCourse)
│  │  ├─ utils/         # auth (JWT/bcrypt), validation (Zod)
│  │  └─ server.ts
│  ├─ prisma/           # schema.prisma + seed.ts
│  └─ Dockerfile
├─ frontend/            # React + Vite (Auth, Dashboard, StudyPlan, AddCourse…)
└─ docker-compose.yml
```

---

## 👤 My role

This was a 3-person team project. Based on the commit history, my contributions were on:

- **Authentication** — register / login flow with bcrypt-hashed passwords and JWT.
- **The React frontend** — the UI components (auth, dashboard, add-course, study plan).
- **The study-plan feature** and the registration flow wiring (frontend ↔ API, CORS).

> For interviews I can speak to the **polyglot-persistence** design (why relational data
> lives in MySQL while flexible progress/plan data lives in MongoDB) and the auth flow.

## 🙏 Credits

Built with teammates **tongosk** and **stampnapat**, whose original commits are kept in
this repository's history. Originally developed under my university GitHub account; this
copy was cleaned (dependencies and build output stripped from git history) and re-homed
here for my portfolio.
