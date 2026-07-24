# 📐 EduFirz — Entity-Relationship Diagram (ERD)

This document describes the **database schema** for EduFirz. The backend runs on **Supabase (PostgreSQL)** with **Row-Level Security (RLS)** enabled on every table. All identity is anchored to Supabase's managed `auth.users` table, which is mirrored 1-to-1 by the application-level `profiles` table.

> **Legend:** `PK` = Primary Key · `FK` = Foreign Key · `UK` = Unique Key

---

## 🗺️ High-Level Diagram

The schema is organized into **five functional domains**:

```mermaid
graph TB
    subgraph Identity["🔐 Identity & Roles"]
        AU[auth.users]
        PR[profiles]
        UR[user_roles]
    end
    subgraph Classroom["🏫 Classroom"]
        CL[classes]
        CS[class_students]
        CA[class_assignments]
        AS[assignment_submissions]
        CN[class_announcements]
    end
    subgraph Assessment["📝 Assessment"]
        QZ[quizzes]
        QQ[quiz_questions]
        QA[quiz_attempts]
    end
    subgraph Study["🃏 Study"]
        DK[decks]
        FC[flashcards]
    end
    subgraph Community["💬 Community & Analytics"]
        FP[forum_posts]
        FR[forum_replies]
        FPV[forum_post_votes]
        FRV[forum_reply_votes]
        SA[study_analytics]
        UAL[user_audit_logs]
        CO[courses]
    end

    AU --- PR
    PR --- UR
    PR --- CL
    CL --- CS
    CL --- CA
    CA --- AS
    CL --- CN
    QZ --- QQ
    QZ --- QA
    CA -.optional.- QZ
    DK --- FC
    FP --- FR
    FP --- FPV
    FR --- FRV

    style Identity fill:#2B7CEE22,stroke:#2B7CEE
    style Classroom fill:#B152E022,stroke:#B152E0
    style Assessment fill:#FACA3822,stroke:#c99a1e
    style Study fill:#2B7CEE22,stroke:#2B7CEE
    style Community fill:#B152E022,stroke:#B152E0
```

---

## 🧩 Full Entity-Relationship Diagram

```mermaid
erDiagram
    auth_users ||--|| profiles : "extends"
    profiles ||--o{ user_roles : "has"
    profiles ||--o{ classes : "teaches"
    profiles ||--o{ class_students : "enrolls as"
    classes ||--o{ class_students : "has"
    classes ||--o{ class_assignments : "contains"
    classes ||--o{ class_announcements : "posts"
    profiles ||--o{ class_announcements : "authors"
    class_assignments ||--o{ assignment_submissions : "receives"
    profiles ||--o{ assignment_submissions : "submits"
    class_assignments }o--o| quizzes : "may attach"
    profiles ||--o{ quizzes : "creates"
    quizzes ||--o{ quiz_questions : "has"
    quizzes ||--o{ quiz_attempts : "attempted in"
    profiles ||--o{ quiz_attempts : "takes"
    profiles ||--o{ decks : "owns"
    decks ||--o{ flashcards : "contains"
    profiles ||--o{ forum_posts : "writes"
    forum_posts ||--o{ forum_replies : "has"
    profiles ||--o{ forum_replies : "writes"
    forum_posts ||--o{ forum_post_votes : "receives"
    forum_replies ||--o{ forum_reply_votes : "receives"
    profiles ||--o{ forum_post_votes : "casts"
    profiles ||--o{ forum_reply_votes : "casts"
    profiles ||--o{ courses : "instructs"
    profiles ||--o{ study_analytics : "generates"
    profiles ||--o{ user_audit_logs : "logged in"

    profiles {
        uuid id PK "FK auth.users"
        text email
        text full_name
        app_role role "student|teacher|admin"
        text subscription_tier
        text preferred_learning_style
        bool quiz_timer
        bool show_hints
        timestamptz created_at
    }

    user_roles {
        uuid id PK
        uuid user_id FK
        app_role role "admin|teacher|student"
        timestamptz created_at
    }

    classes {
        uuid id PK
        text name
        text description
        uuid teacher_id FK
        text join_code UK
        text category
        bool is_active
        jsonb settings
        timestamptz deleted_at
    }

    class_students {
        uuid id PK
        uuid class_id FK
        uuid student_id FK
        timestamptz joined_at
    }

    class_assignments {
        uuid id PK
        uuid class_id FK
        uuid quiz_id FK "nullable"
        text title
        text description
        timestamptz due_date
        int max_points
        text status "active|inactive"
    }

    assignment_submissions {
        uuid id PK
        uuid assignment_id FK
        uuid student_id FK
        uuid graded_by FK "nullable"
        text submission_text
        text file_url
        int grade
        text feedback
        text status "submitted|graded|late"
        timestamptz submitted_at
    }

    class_announcements {
        uuid id PK
        uuid class_id FK
        uuid author_id FK
        text title
        text content
        timestamptz created_at
    }

    quizzes {
        uuid id PK
        text title
        uuid creator_id FK
        text status "draft|published|private"
        text difficulty "easy|medium|hard"
        bool is_public
        int time_limit "minutes"
        int attempts_allowed
        text category
        timestamptz due_date
        timestamptz deleted_at
    }

    quiz_questions {
        uuid id PK
        uuid quiz_id FK
        text question_text
        question_type question_type "5 types"
        text[] options
        text correct_answer
        jsonb correct_answers
        text explanation
        int points
        int order_index
    }

    quiz_attempts {
        uuid id PK
        uuid quiz_id FK
        uuid user_id FK
        jsonb answers
        int score
        int max_score
        int attempt_number
        int time_taken
        int time_remaining_seconds
        timestamptz completed_at
    }

    decks {
        uuid id PK
        uuid user_id FK
        text title
        text description
        text type
        text color
        text[] tags
        bool is_public
        int flashcard_count
        timestamptz deleted_at
    }

    flashcards {
        uuid id PK
        uuid deck_id FK
        text front
        text back
        text hint
        text image_url
        text[] tags
        int position
    }

    forum_posts {
        uuid id PK
        uuid author_id FK
        text title
        text content
        text category
        text[] tags
        int votes
        int reply_count
        bool is_pinned
        bool is_solved
    }

    forum_replies {
        uuid id PK
        uuid post_id FK
        uuid author_id FK
        text content
        int votes
        bool is_solution
    }

    forum_post_votes {
        uuid id PK
        uuid post_id FK
        uuid user_id FK
        text vote_type "up|helpful"
    }

    forum_reply_votes {
        uuid id PK
        uuid reply_id FK
        uuid user_id FK
        text vote_type
    }

    courses {
        uuid id PK
        uuid instructor_id FK
        text title
        text category
        text difficulty
        numeric price
        numeric rating
        int enrollment_count
        bool is_published
    }

    study_analytics {
        uuid id PK
        uuid user_id FK
        text activity_type
        int duration_seconds
        date session_date
        jsonb metadata
    }

    user_audit_logs {
        uuid id PK
        uuid user_id FK
        uuid performed_by FK
        text action_type
        jsonb details
        timestamptz created_at
    }
```

---

## 📋 Entity Reference

### 🔐 Identity & Roles

| Table | Purpose | Key Relationships |
|-------|---------|-------------------|
| **`profiles`** | Application-level user profile that extends Supabase `auth.users` (1:1). Stores name, email, role, subscription tier, and personal learning/notification/privacy preferences. | `id` → `auth.users.id`. Referenced by nearly every other table. |
| **`user_roles`** | Authoritative, secure store of role grants (`admin`, `teacher`, `student`). A user may hold multiple; the app resolves the highest. Guarded by admin-only RLS. | `user_id` → `auth.users.id` · `UNIQUE(user_id, role)` |

> **Role resolution:** the effective role is computed as `admin › teacher › student`. New users are auto-assigned `student` via the `handle_new_user()` trigger.

### 🏫 Classroom

| Table | Purpose | Key Relationships |
|-------|---------|-------------------|
| **`classes`** | A class/course space owned by a teacher, joinable via a unique `join_code`. Soft-deletable. | `teacher_id` → `profiles.id` |
| **`class_students`** | Join table for student enrollment (many-to-many between classes and students). | `class_id` → `classes.id` · `student_id` → `profiles.id` · `UNIQUE(class_id, student_id)` |
| **`class_assignments`** | Classwork items with due dates and point values; may optionally attach a quiz. | `class_id` → `classes.id` · `quiz_id` → `quizzes.id` (nullable, `ON DELETE SET NULL`) |
| **`assignment_submissions`** | A student's submission for an assignment, including grade & feedback from the teacher. | `assignment_id` → `class_assignments.id` · `student_id` → `profiles.id` · `graded_by` → `profiles.id` · `UNIQUE(assignment_id, student_id)` |
| **`class_announcements`** | Announcements posted to a class stream. | `class_id` → `classes.id` · `author_id` → `profiles.id` |

### 📝 Assessment

| Table | Purpose | Key Relationships |
|-------|---------|-------------------|
| **`quizzes`** | Quiz metadata: status (`draft`/`published`/`private`), difficulty, time limit, allowed attempts, category, due date. Soft-deletable. | `creator_id` → `profiles.id` |
| **`quiz_questions`** | Individual questions. `question_type` ∈ {`multiple_choice`, `checkbox`, `essay`, `fill_in_blank`, `true_false`}. `options`/`correct_answer(s)` shape depends on the type. | `quiz_id` → `quizzes.id` |
| **`quiz_attempts`** | A student's attempt with saved answers, score/max-score, timing, and attempt number. Auto-graded and time-tracked server-side via RPC. | `quiz_id` → `quizzes.id` · `user_id` → `profiles.id` |

### 🃏 Study

| Table | Purpose | Key Relationships |
|-------|---------|-------------------|
| **`decks`** | A flashcard deck owned by a user; can be public or private, tagged, and color-coded. Soft-deletable. | `user_id` → `profiles.id` |
| **`flashcards`** | Front/back cards with optional hint, image, tags and ordering `position`. | `deck_id` → `decks.id` |

### 💬 Community & Analytics

| Table | Purpose | Key Relationships |
|-------|---------|-------------------|
| **`forum_posts`** | Community questions/discussions with category, tags, vote & reply counts, pinned/solved flags. | `author_id` → `profiles.id` |
| **`forum_replies`** | Replies to a post; one can be flagged as the accepted `is_solution`. | `post_id` → `forum_posts.id` · `author_id` → `profiles.id` |
| **`forum_post_votes`** / **`forum_reply_votes`** | Per-user votes (`up` / `helpful`) on posts and replies. | → `forum_posts`/`forum_replies` and `profiles` |
| **`courses`** | Catalog of courses (instructor, category, price, rating, enrollment) surfaced on the landing page. | `instructor_id` → `profiles.id` |
| **`study_analytics`** | Time-series log of study activity used for dashboards and insights. | `user_id` → `profiles.id` |
| **`user_audit_logs`** | Audit trail of sensitive actions for admin oversight. | `user_id` → `profiles.id` · `performed_by` → `profiles.id` |

---

## 🔎 Views, Enums & Functions

### View

- **`forum_posts_with_counts`** — a convenience view over `forum_posts` that exposes aggregated `upvotes`, `helpfuls`, and `reply_count` for the forum list.

### Enums

| Enum | Values |
|------|--------|
| `app_role` | `admin`, `teacher`, `student` |
| `question_type` | `multiple_choice`, `checkbox`, `essay`, `fill_in_blank`, `true_false` |

### Database Functions (RPC)

| Function | Purpose |
|----------|---------|
| `has_role(user_id, role)` / `is_admin()` / `is_teacher()` / `is_teacher_of_class(class_id)` | Role checks used inside RLS policies (SECURITY DEFINER to avoid recursion). |
| `join_class_by_code(code)` | Enrolls the current user into a class from a join code. |
| `can_start_quiz_attempt(quiz_id, user_id)` | Validates whether a new attempt is allowed (attempt limits, availability). |
| `start_quiz_timer` / `update_quiz_timer` | Manages server-authoritative quiz countdown state. |
| `submit_quiz_attempt(attempt_id, answers)` | Grades and finalizes a quiz attempt server-side. |
| `check_and_submit_expired_quizzes()` | Auto-submits attempts whose timer has expired. |

---

## 🔒 Security Notes

- **RLS everywhere.** Every table enables Row-Level Security. Students see only their own data (their submissions, attempts, enrollments) plus published/public content; teachers manage content for classes they own; admins have platform-wide access.
- **Roles are not self-serviceable.** Only admins can insert/delete rows in `user_roles`, enforced by RLS.
- **Server-side grading.** Quiz scoring and timers run through `SECURITY DEFINER` RPC functions so correct answers are never trusted from the client.
- **Soft deletes.** Core content tables (`classes`, `quizzes`, `decks`, `flashcards`, `class_assignments`, `forum_*`) use a `deleted_at` timestamp instead of hard deletes.

---

_See also: [Software Architecture Document (SAD)](./SAD.md) · [Quick Guide](./QUICK_GUIDE.md) · [Project README](../README.md)_
