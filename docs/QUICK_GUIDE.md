# ⚡ EduFirz — Quick Guide

A fast, task-oriented companion to get anyone productive in minutes. For the big picture see the [README](../README.md); for technical depth see the [ERD](./ERD.md) and [SAD](./SAD.md).

---

## 🚀 60-Second Start

```mermaid
graph LR
    A["1 · Sign up"] --> B["2 · Confirm email"]
    B --> C["3 · Land on Dashboard"]
    C --> D{"What next?"}
    D -->|Learn| E["Join a class / Study / Take a quiz"]
    D -->|Teach| F["Ask admin for teacher role"]
    style A fill:#2B7CEE,color:#fff
    style F fill:#B152E0,color:#fff
    style E fill:#FACA38,color:#1a1a1a
```

1. Go to **`/signup`** → create your account (or **Continue with Google**).
2. Confirm your email if prompted, then **log in**.
3. You'll arrive at your **Dashboard**. New accounts start as **Students**.
4. Use the left **sidebar** to move between Dashboard · Flashcards · Quizzes · Classes · Forum · Settings.

---

## 🧭 Navigation at a Glance

| Sidebar item | What you'll find |
|--------------|------------------|
| 🏠 **Dashboard** | Your stats, performance chart, and recent activity |
| 🃏 **Flashcards** | Browse, study, and create decks |
| 📝 **Quizzes** | Take quizzes (all roles) · create quizzes (teacher/admin) |
| 🏫 **Classes** | Your classes · join with a code · create (teacher/admin) |
| 💬 **Forum** | Ask questions, reply, and vote |
| ⚙️ **Settings** | Profile, notifications, privacy & learning preferences |

---

## 🎓 Student Cheat Sheet

<details open>
<summary><b>Everything a student needs</b></summary>

| I want to… | Do this |
|------------|---------|
| **Join a class** | **Classes → Join Class →** type the 6-character code from your teacher. |
| **Study flashcards** | **Flashcards →** open a deck → click a card to flip → use hints if stuck. |
| **Take a quiz** | **Quizzes →** pick a *Published* quiz → answer before the timer ends → **Submit**. |
| **Review a quiz** | After submitting, open the attempt to see your score, correct answers & explanations. |
| **Submit an assignment** | Open your class → **Classwork →** choose the assignment → complete/submit before the due date. |
| **Ask a question** | **Forum → New Post →** add a title, details, category & tags. |
| **Mark an answer helpful** | Up-vote posts/replies; the author can mark one reply as the ✅ solution. |
| **Track progress** | **Dashboard →** see flashcards created, quizzes attempted, average score & classes joined. |

</details>

---

## 🧑‍🏫 Teacher Cheat Sheet

> **Note:** teacher powers require the **`teacher`** role. Sign up first, then ask an admin to grant it.

<details open>
<summary><b>The 6-tool teacher workflow</b></summary>

| Tool | How to use it |
|------|---------------|
| 🏫 **Create a class** | **Classes → Create Class →** name + description → share the auto-generated **join code**. |
| 📢 **Announce** | Open the class → **Announcements** tab → post a title + message to everyone enrolled. |
| 📌 **Assign classwork** | Open the class → **Classwork** → create an assignment with a due date & max points (optionally attach a quiz). |
| ✅ **Grade** | Open an assignment's submissions → enter a **grade** and **feedback** per student. |
| 🧠 **Build a quiz** | **Quizzes → New Quiz →** add questions (5 types) → set difficulty, timer, attempts → set status to **Published**. |
| 👨‍👩‍👧‍👦 **Manage roster** | Open the class → **People** tab → view enrolled students & participation. |

</details>

<details>
<summary><b>🧠 Quiz builder — question types</b></summary>

| Type | Use it for | Answer format |
|------|-----------|---------------|
| **Multiple choice** | One correct option | Pick one |
| **Checkbox** | Several correct options | Pick many |
| **True / False** | Binary facts | True or False |
| **Fill-in-the-blank** | Recall & terms | Type into `[blank]` markers (add accepted answers) |
| **Essay** | Open responses | Free text (provide a sample/expected answer) |

**Quiz settings:** `Draft` (private WIP) · `Published` (students can take it) · `Private`. Also configure **difficulty** (easy/medium/hard), **time limit** (minutes; `0` = none), **attempts allowed**, **category**, **due date**, and **points per question** with **explanations**.

</details>

---

## 🛡️ Admin Cheat Sheet

<details>
<summary><b>Platform oversight</b></summary>

| Task | Where |
|------|-------|
| **See all content** | Classes, Quizzes (incl. drafts) and Flashcard decks are all visible to you. |
| **Assign roles** | Add `teacher` / `admin` rows in the `user_roles` table (admin-only, enforced by RLS). |
| **Moderate** | Edit or remove any class, quiz, deck, or forum post. |
| **Audit** | Review sensitive actions recorded in `user_audit_logs`. |

</details>

---

## 🔑 Accounts & Roles

- **Sign-in options:** email + password, or **Google**.
- **Default role:** every new account is a **Student**.
- **Role priority:** if you hold more than one, the app uses the highest — **admin › teacher › student**.
- **Forgot password?** Use **`/forgot-password`** → check your email → set a new password via the reset link.

---

## 🃏 Flashcards — How To

1. **Flashcards → New Deck** (or **Create Flashcards** from the Dashboard).
2. Give the deck a **title**, optional description, **tags**, and choose **public** or **private**.
3. Add cards: **front**, **back**, and an optional **hint** or **image**.
4. Save, then open the deck and **click cards to flip** and study.

> Public decks are visible to all students; private decks stay with you.

---

## 📝 Quizzes — How To (Taking One)

1. **Quizzes →** open any **Published** quiz.
2. If it's timed, the countdown starts — answer each question and **Submit**.
3. See your **score**, the **correct answers**, and per-question **explanations**.
4. Retake if the quiz allows **multiple attempts**.

> Scoring and the timer are handled **on the server**, so results are tamper-proof and consistent.

---

## 💬 Forum — How To

| Action | How |
|--------|-----|
| **Start a topic** | **Forum → New Post →** title, content, category, tags. |
| **Reply** | Open a post → add your reply. |
| **Vote** | Up-vote / mark helpful on posts and replies. |
| **Resolve** | The original poster can mark a reply as the ✅ **solution**. |

---

## 🛠️ Troubleshooting

| Symptom | Try this |
|---------|----------|
| **Can't join a class** | Double-check the 6-character code (case-insensitive) and that the class is active. |
| **Quiz won't start** | You may have hit the **attempts limit**, or the quiz isn't **Published** yet. |
| **Don't see teacher tools** | Your account needs the **teacher** role — ask an admin to grant it. |
| **"Network error" on save** | The Supabase project may be paused or offline — check your connection and project status. |
| **Locked out** | Use **Forgot password** to reset, or sign in with **Google** if you linked it. |

---

## 📎 Handy Reference

| Item | Value |
|------|-------|
| **Local dev URL** | `http://localhost:8080` |
| **Start dev server** | `npm run dev` |
| **Roles** | `student` · `teacher` · `admin` |
| **Quiz statuses** | `draft` · `published` · `private` |
| **Question types** | multiple choice · checkbox · true/false · fill-in-blank · essay |
| **Quiz difficulty** | easy · medium · hard |

---

_See also: [README](../README.md) · [ERD](./ERD.md) · [SAD](./SAD.md)_
