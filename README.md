<div align="center">

<img src="./public/favicon.png" alt="EduFirz logo" width="88" height="88" />

# 🎓 EduFirz

### Connecting Students & Teachers for Better Learning

Empowering education through collaboration — an all-in-one interactive learning platform where students **discover, learn, and grow** with dedicated teachers.

<br/>

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-06B6D4?logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn/ui-000000?logo=shadcnui&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres-3ECF8E?logo=supabase&logoColor=white)
![License](https://img.shields.io/badge/status-active-brightgreen)

</div>

---

## 📑 Table of Contents

- [✨ Overview](#-overview)
- [🚀 Main Features](#-main-features)
- [👥 Roles](#-roles)
- [🧑‍🏫 Teacher Toolkit (6 Features)](#-teacher-toolkit-6-features)
- [🏃 How to Run This Project](#-how-to-run-this-project)
- [📖 How to Use — By Role](#-how-to-use--by-role)
- [🧱 Tech Stack](#-tech-stack)
- [🗂️ Project Structure](#️-project-structure)
- [📚 Documentation](#-documentation)

---

## ✨ Overview

**EduFirz** is a modern, web-based **Learning Management System (LMS)** that brings the classroom online. It combines the collaborative structure of Google Classroom with powerful, self-paced study tools — all wrapped in a fast, glass-morphic, mobile-friendly interface.

Students can join classes with a code, study smart **flashcards**, take timed **quizzes** with instant auto-grading, submit assignments, and ask questions in a community **forum**. Teachers get a complete toolkit to run classes, build assessments, and grade work. Admins oversee the whole platform.

> 💡 Everything runs on a single **Supabase** backend (Postgres + Auth + Row-Level Security), so every piece of data is protected by role-aware access policies out of the box.

<table>
<tr>
<td width="50%">

**🎯 Built for**
- Schools, tutors & study groups
- Self-directed learners
- Teachers who want an all-in-one hub

</td>
<td width="50%">

**⚡ Highlights**
- Role-based access (Student / Teacher / Admin)
- Auto-graded quizzes with 5 question types
- Real-time progress dashboard & analytics

</td>
</tr>
</table>

---

## 🚀 Main Features

The platform is built around **four core pillars**:

| # | Feature | What it does |
|---|---------|--------------|
| 1 | 🃏 **Flashcards** | Create decks and study with animated 3D flip cards, hints, images & tags. Share decks publicly or keep them private. |
| 2 | 📝 **Quizzes** | Timed, auto-graded assessments with **5 question types** (multiple choice, checkbox, true/false, fill-in-the-blank, essay), difficulty levels, attempt limits, and explanations. |
| 3 | 🏫 **Classes** | Google-Classroom-style spaces with **Announcements**, **Classwork/Assignments**, and **People** tabs. Students join instantly with a 6-character class code. |
| 4 | 💬 **Forum** | A community Q&A board with posts, threaded replies, up-votes / helpful votes, categories, tags, pinned topics and "mark as solution". |

<details>
<summary><b>➕ Plus these supporting features…</b></summary>

<br/>

- **📊 Dashboard** — personal analytics: flashcards created, quizzes attempted, average score, classes joined, a 7-day performance chart, and a recent-activity feed.
- **🔐 Authentication** — email/password **and** Google sign-in, email confirmation, and a full forgot/reset-password flow.
- **⚙️ Settings** — profile details, notification preferences, privacy controls, and learning preferences (learning style, quiz timer, hints, review intervals).
- **🎨 Modern UX** — glass-morphism design, light/dark theme support, and responsive layouts powered by shadcn/ui + Tailwind.

</details>

---

## 👥 Roles

EduFirz supports **three roles**, resolved with the priority `admin › teacher › student`. New sign-ups automatically become **students**.

```mermaid
graph TD
    A[👤 New Sign-up] -->|default role| S[🎓 Student]
    S -->|granted by admin| T[🧑‍🏫 Teacher]
    T -->|granted by admin| AD[🛡️ Admin]

    S --- S1["Join classes · Study · Take quizzes · Submit work · Post in forum"]
    T --- T1["Everything a student can + Create classes, quizzes & assignments · Grade · Announce"]
    AD --- AD1["Full platform oversight · Manage all content · Assign roles · Audit logs"]

    style S fill:#2B7CEE,color:#fff,stroke:#1e5bb8
    style T fill:#B152E0,color:#fff,stroke:#8a3bb0
    style AD fill:#FACA38,color:#1a1a1a,stroke:#c99a1e
```

| Role | Access & Responsibilities |
|------|---------------------------|
| 🎓 **Student** | Join classes by code, study flashcards, take quizzes, submit assignments, participate in the forum, and track personal progress. |
| 🧑‍🏫 **Teacher** | Everything a student can do, **plus** create & manage classes, build quizzes and assignments, grade submissions, post announcements, and manage class rosters. |
| 🛡️ **Admin** | Platform-wide oversight — view and manage **all** classes, quizzes and decks, assign roles, moderate the forum, and review audit logs. |

---

## 🧑‍🏫 Teacher Toolkit (6 Features)

Teachers get a dedicated set of tools to run their classroom end-to-end:

| # | Tool | Description |
|---|------|-------------|
| 1 | 🏫 **Create & Manage Classes** | Spin up a class with an auto-generated join code; edit or archive it anytime. |
| 2 | 📢 **Post Announcements** | Broadcast updates, notes and reminders to everyone enrolled in a class. |
| 3 | 📌 **Create Assignments (Classwork)** | Post assignments with due dates and max points — optionally attach a quiz. |
| 4 | ✅ **Grade & Give Feedback** | Review student submissions, assign grades, and leave written feedback. |
| 5 | 🧠 **Build Quizzes** | Author quizzes with 5 question types, timers, difficulty, attempt limits, per-question points & explanations, plus draft / published / private visibility. |
| 6 | 👨‍👩‍👧‍👦 **Manage People (Roster)** | See who's enrolled, track participation, and manage class membership. |

> Teachers can also create **flashcard decks** and share them publicly with all students.

---

## 🏃 How to Run This Project

> **Prerequisite:** [Node.js](https://nodejs.org) 18+ and npm installed. A [Supabase](https://supabase.com) project is required for the backend (auth, database).

### 1️⃣ Clone & install

```sh
# Clone the repository
git clone <YOUR_GIT_URL>
cd edufirz

# Install dependencies
npm install
```

### 2️⃣ Configure environment

Create a `.env` file in the project root with your Supabase credentials:

```env
VITE_SUPABASE_URL=https://<your-project-ref>.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=<your-anon-public-key>
# Optional: base URL used for auth email redirects (defaults to window.location.origin)
VITE_APP_BASE_URL=http://localhost:8080
```

### 3️⃣ Set up the database

Apply the SQL migrations in [`supabase/migrations/`](./supabase/migrations) to your Supabase project — either via the [Supabase CLI](https://supabase.com/docs/guides/cli) or by pasting them into the Supabase SQL Editor:

```sh
# Using the Supabase CLI
supabase link --project-ref <your-project-ref>
supabase db push
```

### 4️⃣ Start the dev server

```sh
npm run dev
```

The app runs at **[http://localhost:8080](http://localhost:8080)** with hot-reload. 🎉

<details>
<summary><b>📦 All available scripts</b></summary>

<br/>

| Script | Description |
|--------|-------------|
| `npm run dev` | Start the Vite dev server (port **8080**) with hot-reload |
| `npm run build` | Production build |
| `npm run build:dev` | Development-mode build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across the project |

</details>

---

## 📖 How to Use — By Role

<details open>
<summary><h3>🎓 As a Student</h3></summary>

1. **Sign up** at `/signup` (or use *Join as Student*) — you're a student by default.
2. **Join a class** → go to **Classes** → *Join Class* → enter the 6-character code from your teacher.
3. **Study flashcards** → open **Flashcards** → pick a deck → flip cards, reveal hints, and review.
4. **Take a quiz** → open **Quizzes** → choose a published quiz → answer within the time limit → get **instant scoring** and explanations.
5. **Do classwork** → inside a class, open **Classwork** → complete and submit assignments before the due date.
6. **Ask & answer** in the **Forum** → post questions, reply, and up-vote helpful answers.
7. **Track progress** on your **Dashboard** — scores, streaks, and recent activity.

</details>

<details>
<summary><h3>🧑‍🏫 As a Teacher</h3></summary>

1. **Get the teacher role** — sign up, then have an admin grant you `teacher` access.
2. **Create a class** → **Classes** → *Create Class* → share the generated **join code** with students.
3. **Post an announcement** → open your class → **Announcements** tab → publish an update.
4. **Build a quiz** → **Quizzes** → *New Quiz* → add questions (5 types), set difficulty, timer & attempts → set status to **Published**.
5. **Assign classwork** → inside a class → **Classwork** → create an assignment (optionally attach a quiz) with a due date and points.
6. **Grade submissions** → open an assignment → review each submission → enter a grade and feedback.
7. **Manage the roster** → **People** tab → see who's enrolled and track participation.

</details>

<details>
<summary><h3>🛡️ As an Admin</h3></summary>

1. **Sign in** with an account that holds the `admin` role (assigned in the `user_roles` table).
2. **Oversee everything** — Classes, Quizzes and Flashcard decks are all visible to you, including drafts.
3. **Assign roles** — promote users to `teacher` or `admin` via the `user_roles` table (protected by admin-only RLS policies).
4. **Moderate content** — edit or remove any class, quiz, deck or forum post across the platform.
5. **Review audit logs** — track sensitive user actions recorded in `user_audit_logs`.

</details>

---

## 🧱 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Framework** | React 18 + TypeScript, built with Vite |
| **UI** | shadcn/ui (Radix primitives) + Tailwind CSS + Lucide icons |
| **Routing** | React Router v6 |
| **Data/State** | TanStack Query, React Context (auth) |
| **Forms & Validation** | React Hook Form + Zod |
| **Charts** | Recharts |
| **Notifications** | Sonner (toasts) |
| **Backend** | Supabase — Postgres, Auth, Row-Level Security, RPC functions |
| **Deployment** | Netlify / Lovable |

---

## 🗂️ Project Structure

```text
edufirz/
├── public/                 # Static assets (favicon, images)
├── src/
│   ├── assets/             # Images used in the app
│   ├── components/         # Reusable UI
│   │   ├── classes/        # Announcements, Classwork, People, Quiz player, Scores
│   │   ├── forum/          # Post list, detail & create modal
│   │   └── ui/             # shadcn/ui component library
│   ├── hooks/              # useAuth, useQuizTimer, etc.
│   ├── integrations/
│   │   └── supabase/       # Client + generated DB types
│   ├── lib/                # Utilities
│   └── pages/              # Route-level screens (Dashboard, Quizzes, Classes…)
├── supabase/
│   └── migrations/         # SQL schema & migrations
└── docs/                   # ERD, Architecture (SAD) & Quick Guide
```

---

## 📚 Documentation

Deeper technical docs live in the [`docs/`](./docs) folder:

| Document | Description |
|----------|-------------|
| 📐 [**Entity-Relationship Diagram (ERD)**](./docs/ERD.md) | The full database schema, tables, and relationships. |
| 🏛️ [**Software Architecture Document (SAD)**](./docs/SAD.md) | System architecture, components, data flow, and security model. |
| ⚡ [**Quick Guide**](./docs/QUICK_GUIDE.md) | A fast, task-oriented walkthrough for every role. |

---

<div align="center">

Made with 💜 for better learning · **EduFirz**

</div>
