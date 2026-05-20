<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=220&section=header&text=Task%20Manager%20Pro&fontSize=70&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Rooms.%20Roles.%20Rituals.%20Real-time.&descSize=18&descAlignY=58" alt="banner" />

<p>
  <a href="https://github.com/gajanand27-05/Task-Manager-Pro"><img alt="repo" src="https://img.shields.io/badge/Task--Manager--Pro-000?style=for-the-badge&logo=github&logoColor=white"></a>
  <img alt="stack" src="https://img.shields.io/badge/Stack-Static%20%2B%20Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white">
  <img alt="status" src="https://img.shields.io/badge/Status-Active-22c55e?style=for-the-badge">
  <img alt="license" src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge">
</p>

<p>
  <img alt="html" src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white">
  <img alt="css" src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white">
  <img alt="js" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img alt="postgres" src="https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="netlify" src="https://img.shields.io/badge/Deploy-Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white">
  <img alt="responsive" src="https://img.shields.io/badge/Responsive-yes-ff69b4?style=flat-square">
</p>

<h3>
  <samp>The opinionated, room-coded, Kanban-flavored task tracker your team didn't know it needed.</samp>
</h3>

<p>
  <a href="#-quick-start">Quick Start</a> ·
  <a href="#-feature-matrix">Features</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-database-schema">Schema</a> ·
  <a href="#-roadmap">Roadmap</a> ·
  <a href="#-author">Author</a>
</p>

</div>

---

## The Pitch

**Task Manager Pro** is a zero-build, static-frontend team workflow app that runs entirely off **Supabase** — no Node server, no Docker, no CI gymnastics. Drop the `public/` folder onto any CDN, point it at a Supabase project, and you have:

- A **room-coded** invite system (think Kahoot for organizations)
- A **role-aware** UI (admin / user split with their own dashboards)
- A **stateful task lifecycle** with submit / approve / reject — not just "todo / done"
- **Triggers in Postgres** doing the heavy lifting so the frontend stays dumb and fast
- **Row-Level Security** as the only line of defense — because we trust the database, not the client

> Built by a third-year engineering student who got tired of Trello pretending to be a workflow tool.

---

## Feature Matrix

<table>
<tr>
<td valign="top" width="50%">

### Admin Superpowers
- Create & name organizations (rooms)
- Generate **6-char room codes** (`A–Z`, `0–9`)
- **Rotate codes** — history kept in `rooms_history`
- Approve / suspend / role-flag users
- Create tasks, assign, prioritize, due-date
- **Approve or reject** submissions (with reason)
- Search, filter, and table-sort everything
- Reports page with completion-rate views

</td>
<td valign="top" width="50%">

### User Powers
- Join with a room code, wait for approval
- See assigned work on a personal dashboard
- **Two views**: classic list **or** Kanban board
- Move tasks: `assigned → in_progress → submitted`
- Get notified when admin approves / rejects
- Read **rejection reasons** and **rework**
- Profile + password change
- Upcoming-deadline highlights

</td>
</tr>
</table>

### Under-the-Hood Goodies

| What | How |
|---|---|
| Realtime-ish notifications | Postgres triggers `INSERT` into `notifications` on assign / approve / reject |
| Auth | Supabase Auth (email + password, reset link flow) |
| Authorization | `role_flags jsonb` + RLS policies using a `security definer` `is_admin()` helper |
| Code rotation audit | Every code change writes a row to `rooms_history` with `rotated_by` |
| Zero build pipeline | Vanilla HTML + ES modules of `<script>` includes — open `index.html` and go |
| Dark theme by default | Because light mode is a crime against night-shift devs |

---

## Architecture

```mermaid
flowchart LR
    subgraph Browser["🌐 Browser"]
        L[Landing] --> A[Auth Pages]
        A --> AD[Admin Pages]
        A --> UD[User Pages]
    end

    subgraph Supabase["⚡ Supabase"]
        AUTH[(Auth)]
        DB[(Postgres + RLS)]
        TRG{{Triggers}}
    end

    AD -->|"REST + JS SDK"| DB
    UD -->|"REST + JS SDK"| DB
    A  -->|"signIn / signUp"| AUTH
    DB --> TRG
    TRG -->|"insert notif"| DB
```

### Task Lifecycle

```mermaid
stateDiagram-v2
    [*] --> assigned: admin creates
    assigned --> in_progress: user "Start Working"
    in_progress --> submitted: user "Submit for Review"
    submitted --> approved: admin approves ✅
    submitted --> rejected: admin rejects ❌
    rejected --> in_progress: user "Rework"
    approved --> [*]
```

### Role Decision Flow

```mermaid
flowchart TD
    S[Sign Up] --> Q{Role?}
    Q -->|Admin| ADM[Create Room<br/>auto-approved]
    Q -->|User| RC[Enter Room Code]
    RC --> V{Code valid?}
    V -->|no| X[❌ rejected]
    V -->|yes| P[Pending approval]
    P --> APR{Admin approves?}
    APR -->|yes| UD[User Dashboard]
    APR -->|no| P
    ADM --> AD[Admin Dashboard]
```

---

## Database Schema

```mermaid
erDiagram
    ROOMS ||--o{ USERS_INFO : "has"
    ROOMS ||--o{ TASKS      : "scopes"
    ROOMS ||--o{ ROOMS_HISTORY : "audits"
    USERS_INFO ||--o{ TASKS  : "assigned"
    USERS_INFO ||--o{ NOTIFICATIONS : "receives"
    TASKS ||--o{ NOTIFICATIONS : "triggers"

    ROOMS {
        uuid id PK
        text name
        text current_code UK
        uuid created_by
        bool is_active
    }
    USERS_INFO {
        uuid id PK
        text username
        text email
        uuid room_id FK
        jsonb role_flags
        bool approved
    }
    TASKS {
        uuid id PK
        uuid room_id FK
        uuid assigned_to FK
        text title
        text status
        text priority
        date due_date
        text rejection_reason
    }
    NOTIFICATIONS {
        uuid id PK
        uuid user_id FK
        uuid task_id FK
        text type
        bool is_read
    }
    ROOMS_HISTORY {
        uuid id PK
        uuid room_id FK
        text old_code
        text new_code
        uuid rotated_by
    }
```

Five tables. Three triggers (`notify_task_assigned`, `notify_task_approved`, `notify_task_rejected`). One approval-request trigger. All RLS-enabled.

---

## Quick Start

> No npm. No webpack. No tears.

### 1. Create a Supabase project
Go to [supabase.com](https://supabase.com), spin up a project, grab the **Project URL** and **anon key** from `Settings → API`.

### 2. Run the SQL
In the Supabase SQL editor, run **in order**:
```bash
sql/schema.sql      # tables, indexes, RLS, is_admin(), generate_room_code()
sql/functions.sql   # task lifecycle triggers
```

### 3. Wire up the client
Edit `public/assets/js/core/supabaseClient.js`:
```js
const SUPABASE_URL = "https://<your-project>.supabase.co";
const SUPABASE_ANON_KEY = "<your-anon-key>";
```

### 4. Serve it
```bash
# any static server works
npx serve public
# or
python -m http.server 8000 -d public
```

### 5. Deploy
Drop `public/` into Netlify / Vercel / Cloudflare Pages / a USB stick taped to a Raspberry Pi.

---

## Project Structure

```
Task-Manager-Pro/
├─ public/
│  ├─ index.html              ← landing
│  ├─ auth/                   ← login, signup, forgot-password
│  ├─ admin/                  ← dashboard, users, tasks, rooms, reports, settings
│  ├─ user/                   ← dashboard, tasks, notifications, profile
│  └─ assets/
│     ├─ css/                 ← main, landing, enhancements + components/
│     └─ js/
│        ├─ core/             ← supabaseClient, auth, utils, validation
│        ├─ admin/            ← dashboard, users, tasks, rooms
│        └─ user/             ← dashboard, tasks
├─ sql/
│  ├─ schema.sql              ← tables, RLS, helper fns
│  └─ functions.sql           ← lifecycle triggers
├─ DEPLOYMENT.md
├─ FEATURES.md
├─ GETTING_STARTED.md
├─ SETUP.md
└─ README.md ← you are here
```

---

## Honest Numbers

```
 Pages.............. 14 HTML pages
 JS modules......... 10
 CSS files.......... 11 (split by component)
 SQL tables......... 5
 SQL triggers....... 4
 Build steps........ 0
 Servers to run..... 0
 Excuses left....... 0
```

---

## Roadmap

- [ ] Task comments + @mentions
- [ ] File attachments (Supabase Storage)
- [ ] Recurring tasks & templates
- [ ] CSV bulk import
- [ ] 2FA on admin accounts
- [ ] Task time-tracking (estimated vs actual)
- [ ] Slack / Discord webhooks on lifecycle events
- [ ] Gantt + timeline views
- [ ] Mobile shell (Capacitor / React Native)

PRs welcome. Spite-driven contributions especially welcome.

---

## Known Trade-offs (because honesty > marketing)

- **Admin RLS is room-wide-ish, not strictly room-scoped.** The policies key on `is_admin(auth.uid())` without joining on `room_id`. Good enough for single-tenant deploys; tighten before multi-tenant.
- **Anon key ships in client JS.** That's fine *only* if RLS is correct — treat the policies as the security boundary, not the key.
- **No automated tests yet.** Manual smoke tests + Supabase dashboard. Coming.
- **`seed.sql` is referenced in docs but not yet committed.** It's on the list.

---

## Contributing

1. Fork
2. Branch: `feat/your-idea`
3. Commit with a verb (`add`, `fix`, `wire`, `nuke`)
4. PR with a screenshot if it's UI
5. Be kind in reviews

---

## Author

<table>
<tr>
<td valign="top">
<img src="https://github.com/gajanand27-05.png" width="120" align="left" alt="avatar" />
</td>
<td valign="top">

### Gajanand Dhayagode
Third-year AIML undergrad. Builds RL environments, RAG observability stacks, and weekend side-quests like this one. Believes scale buys vocabulary, but **sequencing buys judgment**.

📫 **gajanandvd2005@gmail.com**
🐙 **[github.com/gajanand27-05](https://github.com/gajanand27-05)**
🗂️ **[Task-Manager-Pro](https://github.com/gajanand27-05/Task-Manager-Pro)**

</td>
</tr>
</table>

---

## License

MIT — do whatever you want, just don't blame me when your room code gets shoulder-surfed.

<div align="center">

<sub>Built with ☕, vanilla JavaScript, and an unreasonable amount of opinions.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=110&section=footer" alt="footer" />

</div>
