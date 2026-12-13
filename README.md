# PulseGrid

### Multi-department project planning, delivery, and operations in one workspace

PulseGrid is a full-stack project operations platform that brings project pipelines, departmental work, employee assignments, schedules, reporting, and team communication into one coordinated system. It is designed for organizations that need a clearer view of project progress, ownership, workload, and delivery risk across teams.

**[Open the live demo](https://pulsegrid-26f18.web.app)**

---

## At a glance

- **Product:** Enterprise multi-department project pipeline and AI operations platform
- **Client:** Flutter application, with Firebase Hosting configured for the web release
- **Backend:** Supabase Auth and PostgreSQL, with database policies and Deno Edge Functions
- **Departments:** BD, R&D, 2D, 3D, and PMO
- **Languages:** English and Arabic, including left-to-right and right-to-left layouts
- **Access model:** Super Admin, Admin, and Employee roles, with permission controls and department scoping

## What PulseGrid does

### Project and department delivery

- Manage clients, projects, lifecycle states, and department workstreams in a shared pipeline.
- Plan departmental schedules in an interactive calendar matrix or Gantt-style timeline.
- Review planned and actual dates, update work inline, filter by department or employee, and search across operational records.
- Generate collision-safe project numbers and apply database-backed business rules to important changes.

### Assignments, workload, and progress

- Assign employees to department work with workload points, owners, statuses, and planned dates.
- Pause and resume assignments while retaining their work history.
- Calculate progress at assignment, workstream, and project level using workload-weighted completion.
- Account for configured weekends, holidays, working-day overrides, and paused periods when calculating work duration.

### Analytics and exports

- Review company-wide, department, and employee analytics.
- Explore interactive charts for workload, delivery, timelines, and project health.
- Export operational reports to PDF and Excel.
- Use global search to find relevant work across the workspace.

### Organization, access, and accountability

- Invite and manage users through Supabase Auth and server-side functions.
- Apply role-based permissions and department-scoped access, backed by PostgreSQL Row-Level Security policies.
- Configure roles and permissions for administrative control.
- Keep an audit history of important operational changes, including status overrides, workload edits, and assignment reopenings.

### Team communication and personal workspace

- Deliver due-soon and overdue reminders through an application notification outbox and configured email service.
- Use an internal direct mailbox for role-aware team communication.
- Keep private notes with categories and checklists.

### AI assistance

- Generate project kickoff blueprints and structured project suggestions.
- Get workload-aware assignment recommendations and executive risk summaries.
- Summarize audit activity and polish writing in personal notes.
- Route AI requests through Supabase Edge Functions; actions that change data are subject to permission checks and user confirmation.

### Accessible interface

- Switch between English and Arabic, with RTL support for Arabic.
- Use light and dark themes and responsive layouts for desktop, tablet, and mobile-sized screens.

## How the system is built

PulseGrid uses a feature-oriented Clean Architecture structure. The Flutter client separates presentation, domain, and data responsibilities; BLoC and Cubit manage application state, and `go_router` handles navigation. The Supabase backend provides authentication, PostgreSQL persistence, Realtime capabilities, database functions, and Row-Level Security. Deno Edge Functions handle privileged workflows such as user invitations, email processing, scheduled notifications, risk digests, and AI assistance.

```text
Flutter client
  ├── Feature modules and responsive UI
  ├── BLoC / Cubit state management
  └── Supabase client
        ├── Supabase Auth and PostgreSQL
        ├── Row-Level Security and SQL functions
        └── Deno Edge Functions ── AI and email integrations

Firebase Hosting serves the configured web build.
```

### Technology

| Area | Technologies |
| --- | --- |
| Application | Flutter, Dart, Material |
| Architecture and state | Clean Architecture, BLoC, Cubit, Equatable |
| Navigation and localization | `go_router`, Flutter localization, `intl` |
| Backend and data | Supabase, PostgreSQL, PostgREST, Realtime, SQL migrations, Row-Level Security |
| Server-side workflows | Deno Supabase Edge Functions |
| AI and email | Google Gemini integration, SMTP email processing |
| Reporting | PDF generation, Excel export, printing |
| Web hosting | Firebase Hosting |

## My role

**Yasser Ashraf — Flutter and Full-Stack Application Developer**

Designed and implemented PulseGrid across the client application and its Supabase backend: translating operational workflows into product features, structuring the Flutter app, building the project and workforce modules, and implementing the data model, SQL business rules, access policies, and server-side functions. The work also covers bilingual responsive UI, analytics and exports, notifications and internal messaging, and permission-aware AI workflows.

## Run locally

### Requirements

- Flutter SDK compatible with the constraints in [`pubspec.yaml`](pubspec.yaml)
- A Supabase project with the required schema and Edge Functions deployed
- Supabase URL and anon key for the target environment

### Configure

Create `env.dev.json` in the repository root. This file is ignored by Git so environment credentials stay out of commits.

```json
{
  "SUPABASE_URL": "https://your-project.supabase.co",
  "SUPABASE_ANON_KEY": "your-supabase-anon-key"
}
```

### Install and launch

```bash
flutter pub get
flutter gen-l10n
flutter run -d chrome --dart-define-from-file=env.dev.json
```

Build the web application with:

```bash
flutter build web --dart-define-from-file=env.dev.json --no-tree-shake-icons
```

The Supabase migrations are in [`supabase/migrations`](supabase/migrations). Edge Functions are in [`supabase/functions`](supabase/functions). Server-side integrations such as AI and SMTP require their respective secrets to be configured in the Supabase project; never put service-role or provider secrets in the Flutter client.

## Repository map

```text
lib/                    Flutter application and feature modules
  app/                  App setup and routing
  core/                 Shared networking, localization, theme, and UI
  features/             Product modules (projects, assignments, analytics, etc.)
supabase/
  migrations/           PostgreSQL schema and business-rule migrations
  functions/            Deno Edge Functions and shared server code
  tests/                SQL security and database checks
test/                   Flutter unit, widget, and feature tests
web/                    Flutter web entry point and application icons
```

## Contact

- **Email:** [yasserashraf3142@gmail.com](mailto:yasserashraf3142@gmail.com)
- **WhatsApp:** [+20 150 771 9037](https://wa.me/201507719037)
- **LinkedIn:** [linkedin.com/in/yasserashraf](https://www.linkedin.com/in/yasserashraf/)
- **Portfolio:** [yasser-ashraf-production-ready-mobile-apps.vercel.app](https://yasser-ashraf-production-ready-mobile-apps.vercel.app/)
- **Live demo:** [pulsegrid-26f18.web.app](https://pulsegrid-26f18.web.app)

---

*PulseGrid — a unified operational view for projects, people, and progress.*
