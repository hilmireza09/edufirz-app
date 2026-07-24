# 🏛️ EduFirz — Software Architecture Document (SAD)

| | |
|---|---|
| **Project** | EduFirz — Learning Management Platform |
| **Architecture style** | Single-Page Application (SPA) + Backend-as-a-Service (BaaS) |
| **Frontend** | React 18 · TypeScript · Vite · Tailwind CSS · shadcn/ui |
| **Backend** | Supabase (PostgreSQL · Auth · Row-Level Security · RPC) |
| **Status** | Active |

---

## 1. Introduction

### 1.1 Purpose
This document describes the software architecture of **EduFirz**, a web-based learning management system that connects students and teachers. It covers the system's structure, components, data flow, security model, and deployment topology.

### 1.2 Scope
EduFirz delivers four core capabilities — **Flashcards**, **Quizzes**, **Classes**, and a **Forum** — plus dashboards, authentication, and role-based administration for **students**, **teachers**, and **admins**.

### 1.3 Architectural Goals & Constraints
- **Serverless / BaaS first** — no custom application server; the browser talks directly to Supabase, which enforces all authorization at the database layer.
- **Security by default** — every table is protected by Row-Level Security (RLS); sensitive logic (grading, timers, role checks) runs in `SECURITY DEFINER` database functions.
- **Fast, modern UX** — client-side routing, optimistic UI, glassmorphic responsive design, light/dark theming.
- **Type-safe end to end** — TypeScript types generated from the database schema.

---

## 2. System Context (C4 — Level 1)

```mermaid
graph TB
    student([🎓 Student])
    teacher([🧑‍🏫 Teacher])
    admin([🛡️ Admin])

    subgraph edufirz["EduFirz Platform"]
        spa["🖥️ Web App (React SPA)"]
        supa["🗄️ Supabase Backend<br/>Postgres · Auth · RLS · Storage"]
    end

    google["🔑 Google OAuth"]
    email["📧 Email (confirm / reset)"]

    student -->|uses| spa
    teacher -->|uses| spa
    admin -->|uses| spa
    spa <-->|"HTTPS · REST / RPC · JWT"| supa
    supa -->|federated sign-in| google
    supa -->|transactional mail| email

    style spa fill:#2B7CEE,color:#fff
    style supa fill:#3ECF8E,color:#08321f
    style edufirz fill:#f5f7fb,stroke:#B152E0
```

**Actors**
- **Student** — joins classes, studies, takes quizzes, submits work, participates in the forum.
- **Teacher** — authors content, grades submissions, manages classes and rosters.
- **Admin** — oversees the entire platform and assigns roles.

**External systems**
- **Google OAuth** — federated sign-in via Supabase Auth.
- **Email provider** — sign-up confirmation and password-reset messages.

---

## 3. High-Level Architecture

EduFirz is a **client-heavy SPA** backed by Supabase. There is no bespoke middle tier — authorization, validation, and sensitive business logic live in the database.

```mermaid
graph LR
    subgraph client["🖥️ Browser (Client)"]
        direction TB
        ui["UI Layer<br/>Pages · Components · shadcn/ui"]
        state["State Layer<br/>TanStack Query · Auth Context"]
        sdk["Supabase JS Client"]
        ui --> state --> sdk
    end

    subgraph baas["☁️ Supabase (BaaS)"]
        direction TB
        auth["Auth (GoTrue)<br/>JWT · OAuth"]
        pg["PostgreSQL<br/>Tables · Views"]
        rls["Row-Level Security<br/>Policies"]
        rpc["RPC Functions<br/>Grading · Timers · Roles"]
        auth --> pg
        rls --- pg
        rpc --> pg
    end

    sdk <-->|"HTTPS + JWT"| auth
    sdk <-->|"PostgREST"| rls
    sdk <-->|"rpc()"| rpc

    style client fill:#2B7CEE18,stroke:#2B7CEE
    style baas fill:#3ECF8E18,stroke:#3ECF8E
```

### 3.1 Layered Responsibilities

| Layer | Technology | Responsibility |
|-------|-----------|----------------|
| **Presentation** | React + shadcn/ui + Tailwind | Screens, routing, forms, animations, theming |
| **Client state / data** | TanStack Query, React Context | Server-state caching, auth session, mutations |
| **Access / SDK** | `@supabase/supabase-js` | Auth calls, PostgREST queries, RPC invocation |
| **Authorization** | Supabase RLS policies | Row-level access control per role/ownership |
| **Business logic** | Postgres functions (RPC) | Quiz grading, timers, enrollment, role checks |
| **Persistence** | PostgreSQL | Relational storage, constraints, soft deletes |

---

## 4. Component View (Frontend)

```mermaid
graph TD
    root["main.tsx → App.tsx"]
    root --> providers["Providers<br/>QueryClient · Tooltip · AuthProvider · BrowserRouter"]
    providers --> routes["Routes"]

    routes --> public["Public<br/>Index · Login · Signup · Forgot/Reset Password"]
    routes --> protected["ProtectedRoute (guard)"]

    protected --> dash["Dashboard"]
    protected --> fc["Flashcards · CreateDeck"]
    protected --> qz["Quizzes · QuizTake · QuizReview"]
    protected --> cls["Classes · ClassDetails · EditClass"]
    protected --> fr["Forum"]
    protected --> set["Settings"]

    cls --> tabs["Announcements · Classwork · People · QuizPlayer · AssignmentScores"]
    fr --> frcmp["ForumPostList · ForumPostDetail · CreatePostModal"]

    style protected fill:#FACA38,color:#1a1a1a
    style providers fill:#B152E0,color:#fff
```

### 4.1 Key Modules

| Module | Location | Role |
|--------|----------|------|
| **App shell** | `src/App.tsx` | Wires providers and the full route table. |
| **Auth** | `src/hooks/useAuth.tsx` | Session lifecycle, sign-in/up, Google OAuth, password reset, role resolution. |
| **Route guard** | `src/components/ProtectedRoute.tsx` | Redirects unauthenticated users away from protected pages. |
| **Supabase client** | `src/integrations/supabase/client.ts` | Configured SDK instance; `types.ts` holds generated DB types. |
| **Feature pages** | `src/pages/*` | One screen per capability (Dashboard, Quizzes, Classes, Flashcards, Forum, Settings). |
| **Class components** | `src/components/classes/*` | Announcements, Classwork, People, Quiz player, Assignment scores. |
| **UI kit** | `src/components/ui/*` | shadcn/ui primitives (buttons, dialogs, tabs, forms…). |

### 4.2 Routing Map

| Path | Screen | Access |
|------|--------|--------|
| `/` | Landing page | Public |
| `/login`, `/signup`, `/forgot-password`, `/reset-password` | Auth flows | Public |
| `/dashboard` | Progress dashboard | Authenticated |
| `/flashcards`, `/flashcards/new`, `/flashcards/decks/:id/edit` | Flashcards | Authenticated |
| `/quizzes`, `/quizzes/:id/take`, `/quizzes/:id/review/:attemptId` | Quizzes | Authenticated |
| `/classes`, `/classes/:id/*`, `/classes/:id/edit` | Classes | Authenticated |
| `/forum/*` | Forum | Authenticated |
| `/settings` | Settings | Authenticated |

---

## 5. Data Architecture

The relational schema spans five domains — Identity, Classroom, Assessment, Study, and Community/Analytics. See the dedicated **[Entity-Relationship Diagram (ERD)](./ERD.md)** for the complete model.

**Design principles**
- `profiles` mirrors `auth.users` 1:1 and is the hub referenced by all domain tables.
- Roles are stored separately in `user_roles` (not trusted from the client).
- Core content uses **soft deletes** (`deleted_at`) to preserve history.
- Type-flexible fields (quiz `options`, `answers`, class `settings`) use `JSONB`.

---

## 6. Security Architecture

### 6.1 Authentication
- **Supabase Auth (GoTrue)** issues JWTs on email/password or Google OAuth sign-in.
- The JWT is attached to every request; PostgREST and RLS read `auth.uid()` from it.
- A database trigger (`handle_new_user`) provisions a `profiles` row and a default `student` role on sign-up.

### 6.2 Authorization (Role Model)

```mermaid
graph LR
    j["JWT · auth.uid()"] --> ur["user_roles lookup"]
    ur --> resolve{"Resolve highest"}
    resolve -->|admin| a["🛡️ Full access"]
    resolve -->|teacher| t["🧑‍🏫 Owns classes & content"]
    resolve -->|student| s["🎓 Own data + published/public"]

    style a fill:#FACA38,color:#1a1a1a
    style t fill:#B152E0,color:#fff
    style s fill:#2B7CEE,color:#fff
```

- **Row-Level Security** on every table. Representative policies:
  - *Students* read published quizzes, public/own decks, and only their own submissions/attempts/enrollments.
  - *Teachers* fully manage classes they own and all nested content (assignments, announcements, submissions, rosters).
  - *Admins* bypass ownership checks platform-wide.
- **`SECURITY DEFINER` functions** (`has_role`, `is_admin`, `is_teacher_of_class`) centralize role checks and avoid RLS recursion.

### 6.3 Trust Boundaries
- The client is **untrusted**. Correct quiz answers, scores, and timers are never accepted from the browser — grading happens inside `submit_quiz_attempt` and timing inside `start_quiz_timer` / `update_quiz_timer`.
- Role escalation is impossible from the client: only admins can write to `user_roles`.

---

## 7. Key Runtime Flows

### 7.1 Authentication & Session Bootstrap

```mermaid
sequenceDiagram
    actor U as User
    participant SPA as React App
    participant Auth as Supabase Auth
    participant DB as Postgres (profiles/user_roles)

    U->>SPA: Enter credentials / Google
    SPA->>Auth: signInWithPassword() / signInWithOAuth()
    Auth-->>SPA: Session + JWT
    SPA->>SPA: onAuthStateChange sets user/session
    SPA->>DB: fetch profile + roles (RLS scoped)
    DB-->>SPA: profile + effective role
    SPA-->>U: Redirect to /dashboard
```

### 7.2 Taking a Quiz (server-authoritative grading)

```mermaid
sequenceDiagram
    actor S as Student
    participant SPA as Quiz UI
    participant RPC as RPC Functions
    participant DB as Postgres

    S->>SPA: Open quiz → Start
    SPA->>RPC: can_start_quiz_attempt(quiz, user)
    RPC-->>SPA: allowed? (attempt limits)
    SPA->>RPC: start_quiz_timer(attempt, limit)
    RPC->>DB: persist timer state
    S->>SPA: Answer questions
    SPA->>RPC: submit_quiz_attempt(attempt, answers)
    RPC->>DB: grade & store score/max_score
    RPC-->>SPA: score + explanations
    SPA-->>S: Result + review
```

### 7.3 Joining a Class & Submitting Classwork

```mermaid
sequenceDiagram
    actor S as Student
    participant SPA as App
    participant RPC as join_class_by_code
    participant DB as Postgres

    S->>SPA: Enter 6-char class code
    SPA->>RPC: join_class_by_code(code)
    RPC->>DB: insert class_students (if valid)
    DB-->>SPA: enrollment confirmed
    S->>SPA: Open Classwork → submit assignment
    SPA->>DB: insert assignment_submissions (RLS: own only)
    Note over DB: Teacher later sets grade + feedback
```

---

## 8. Deployment View

```mermaid
graph TB
    subgraph dev["👩‍💻 Developer"]
        code["Source (Git)"]
    end
    subgraph edge["🌐 Static Host (Netlify / Lovable)"]
        cdn["CDN — built SPA (HTML/JS/CSS)"]
    end
    subgraph cloud["☁️ Supabase Cloud"]
        go["Auth (GoTrue)"]
        db["PostgreSQL + RLS"]
        st["Storage"]
    end
    browser["🧑 User Browser"]

    code -->|"vite build → deploy"| cdn
    browser -->|"HTTPS"| cdn
    browser <-->|"HTTPS + JWT"| go
    browser <-->|"PostgREST / RPC"| db
    browser <-->|"signed URLs"| st

    style cdn fill:#2B7CEE,color:#fff
    style db fill:#3ECF8E,color:#08321f
```

| Environment | Details |
|-------------|---------|
| **Local dev** | `npm run dev` → Vite dev server on **port 8080** with HMR. |
| **Build** | `npm run build` → static assets in `dist/`. |
| **Hosting** | Static bundle served via CDN (Netlify / Lovable). No app server. |
| **Backend** | Supabase-managed Postgres, Auth, and Storage. Schema applied from `supabase/migrations/`. |
| **Config** | `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`, `VITE_APP_BASE_URL` via `.env`. |

---

## 9. Cross-Cutting Concerns

| Concern | Approach |
|---------|----------|
| **Server-state management** | TanStack Query caches reads and coordinates mutations/invalidations. |
| **Client/session state** | React Context (`AuthProvider`) exposes user, session, profile, and auth actions. |
| **Forms & validation** | React Hook Form + Zod schemas with `@hookform/resolvers`. |
| **Notifications** | Sonner toasts for success/error feedback across flows. |
| **Theming** | CSS custom properties (HSL design tokens) with light/dark support and glassmorphism utilities. |
| **Error handling** | Try/catch around SDK calls with user-facing toasts; network/paused-project errors handled explicitly. |
| **Data integrity** | DB `CHECK` constraints (statuses, difficulty, question types), unique keys, and soft deletes. |
| **Type safety** | Generated `types.ts` keeps client queries aligned with the schema. |

---

## 10. Non-Functional Requirements

| Attribute | How it's addressed |
|-----------|--------------------|
| **Security** | RLS on all tables, server-side grading, admin-gated role management, JWT auth. |
| **Performance** | SPA + CDN delivery, query caching, list pagination, lean list queries (fetch only needed columns). |
| **Scalability** | Stateless client + managed Postgres; scales horizontally at the hosting/CDN edge. |
| **Maintainability** | Clear layer separation, generated types, reusable UI kit, migration-based schema evolution. |
| **Usability** | Responsive design, dark mode, instant feedback, familiar Classroom-style UX. |
| **Portability** | Standard web bundle; deployable to any static host. |

---

## 11. Architecture Decisions (Summary)

| Decision | Rationale |
|----------|-----------|
| **BaaS (Supabase) over a custom backend** | Faster delivery, built-in auth & RLS, less operational overhead. |
| **RLS as the primary authorization mechanism** | Enforces access at the data layer regardless of client bugs. |
| **RPC for grading & timers** | Keeps correct answers and time state server-authoritative. |
| **Separate `user_roles` table** | Prevents client-side privilege escalation. |
| **Soft deletes** | Preserves academic records and enables recovery/audit. |
| **shadcn/ui + Tailwind** | Accessible, composable components with full styling control. |

---

_See also: [Entity-Relationship Diagram (ERD)](./ERD.md) · [Quick Guide](./QUICK_GUIDE.md) · [Project README](../README.md)_
