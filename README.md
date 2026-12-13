# PulseGrid

### Multi-department project planning, delivery, and operations in one workspace

PulseGrid is a full-stack project operations platform that brings project pipelines, departmental work, employee assignments, schedules, reporting, and team communication into one coordinated system. It is designed for organizations that need a clearer view of project progress, ownership, workload, and delivery risk across teams.

**[Open the live demo](https://pulsegrid-26f18.web.app)**

### Demo access

Use the demo accounts below to sign in and explore PulseGrid. These credentials are intended for the public demo environment only.

| Role | Email | Password | Access scope |
| --- | --- | --- | --- |
| Admin | `yassermohammed3142@gmail.com` | `testadmin12` | Company-wide operational access |
| Employee | `yasergaber143210@gmail.com` | `test@123` | Employee access, limited by department membership |
| Employee | `omarahmed3142@gmail.com` | `test@123` | Employee access, limited by department membership |

Demo accounts and data may be reset periodically. Please use these accounts for evaluation only and do not store personal or sensitive information in the demo workspace.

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

## System Design

The diagrams below describe PulseGrid's product context, application layers, backend access, data model, authorization, business processing, notifications, deployment shape, and a reference data migration workflow. GitHub renders these Mermaid diagrams directly from the Markdown source.

### 1. System Context

Shows the user roles and client applications around PulseGrid, and how the Flutter client connects to Supabase services and external delivery providers. Native apps are shown as a future client.

```mermaid
---
title: "PulseGrid — System Context Diagram"
---
flowchart TB
    SA["Super Admin"]
    AD["Admin"]
    EM["Employee"]
    subgraph CLIENTS["Client Applications"]
        WEB["Flutter Web Application"]
        MOBILE["Future Flutter Android / iOS Apps"]
    end
    subgraph PLATFORM["PulseGrid Platform"]
        API["Supabase Backend"]
        DB[("PostgreSQL Database")]
        AUTH["Supabase Auth"]
        REALTIME["Supabase Realtime"]
        EDGE["Supabase Edge Functions"]
    end
    HOST["Firebase Hosting"]
    FCM["Firebase Cloud Messaging"]
    EMAIL["Email Delivery Provider"]
    SA --> WEB
    AD --> WEB
    EM --> WEB
    SA -.-> MOBILE
    AD -.-> MOBILE
    EM -.-> MOBILE
    HOST --> WEB
    WEB <--> API
    MOBILE <--> API
    API --> AUTH
    API --> DB
    API --> REALTIME
    API --> EDGE
    EDGE --> FCM
    EDGE --> EMAIL
    REALTIME -.-> WEB
    REALTIME -.-> MOBILE
    FCM -.-> MOBILE
    FCM -.-> WEB
```

### 2. Deployment and Infrastructure Architecture

Maps browser clients, Firebase Hosting, Supabase services, PostgreSQL controls, and external integrations. Native apps, FCM, and Storage are included as infrastructure context where configured or planned; the Flutter web client and Supabase database are the primary implemented paths.

```mermaid
---
title: "PulseGrid — Deployment and Infrastructure Architecture"
---
flowchart TB
    subgraph USERS["User Devices"]
        DESKTOP["Desktop Browser"]
        TABLET["Tablet Browser"]
        MOBILE_BROWSER["Mobile Browser"]
        NATIVE["Future Android / iOS App"]
    end
    subgraph FIREBASE["Firebase Infrastructure"]
        HOSTING["Firebase Hosting"]
        WEB_ASSETS["Flutter Web Build Assets"]
        FCM["Firebase Cloud Messaging"]
    end
    subgraph SUPABASE["Supabase Cloud Project"]
        GATEWAY["Supabase API Gateway"]
        subgraph SERVICES["Supabase Services"]
            AUTH["Supabase Auth"]
            REST["PostgREST API"]
            REALTIME["Realtime Service"]
            FUNCTIONS["Edge Functions"]
        end
        subgraph DATABASE["PostgreSQL"]
            TABLES[("Application Tables")]
            RLS["Row Level Security"]
            RPC["Database Functions / RPC"]
            TRIGGERS["Database Triggers"]
        end
        STORAGE["Supabase Storage"]
    end
    EMAIL["External Email Provider"]
    DESKTOP --> HOSTING
    TABLET --> HOSTING
    MOBILE_BROWSER --> HOSTING
    HOSTING --> WEB_ASSETS
    WEB_ASSETS --> DESKTOP
    WEB_ASSETS --> TABLET
    WEB_ASSETS --> MOBILE_BROWSER
    NATIVE --> GATEWAY
    DESKTOP <--> GATEWAY
    TABLET <--> GATEWAY
    MOBILE_BROWSER <--> GATEWAY
    GATEWAY --> AUTH
    GATEWAY --> REST
    GATEWAY --> REALTIME
    GATEWAY --> FUNCTIONS
    REST --> RLS
    RLS --> TABLES
    RPC --> TABLES
    TRIGGERS --> TABLES
    FUNCTIONS --> RPC
    FUNCTIONS --> FCM
    FUNCTIONS --> EMAIL
    REALTIME -.-> DESKTOP
    REALTIME -.-> TABLET
    REALTIME -.-> MOBILE_BROWSER
    REALTIME -.-> NATIVE
    FCM -.-> MOBILE_BROWSER
    FCM -.-> NATIVE
    GATEWAY <--> STORAGE
```

### 3. Flutter Application Architecture

Shows the presentation, domain, and data layers, feature modules, state management, and shared concerns used by the Flutter client.

```mermaid
---
title: "PulseGrid — Flutter Application Architecture"
---
flowchart TB
    subgraph PRESENTATION["Presentation Layer"]
        APP["Application Entry Point"]
        ROUTER["App Router"]
        SHELL["Responsive Application Shell"]
        subgraph FEATURES["Feature Modules"]
            AUTH_UI["Authentication UI"]
            DASH_UI["Dashboard UI"]
            PROJECT_UI["Project Management UI"]
            WORKSTREAM_UI["Workstream Management UI"]
            ASSIGNMENT_UI["Assignment Management UI"]
            CALENDAR_UI["Calendar and Timeline UI"]
            ANALYTICS_UI["Analytics and Reports UI"]
            ADMIN_UI["Administration UI"]
            NOTIFICATION_UI["Notifications UI"]
        end
        STATE["BLoC / Cubit State Management"]
        WIDGETS["Shared Widgets and Design System"]
    end
    subgraph DOMAIN["Domain Layer"]
        ENTITIES["Business Entities"]
        USECASES["Use Cases"]
        REPOSITORIES["Repository Contracts"]
        SERVICES["Domain Services"]
    end
    subgraph DATA["Data Layer"]
        REPO_IMPL["Repository Implementations"]
        SUPABASE_DS["Supabase Data Sources"]
        AUTH_DS["Authentication Data Source"]
        REALTIME_DS["Realtime Data Source"]
        FCM_DS["Firebase Messaging Data Source"]
    end
    subgraph CROSSCUTTING["Cross-Cutting Concerns"]
        RESPONSIVE["Responsive and Adaptive Layout"]
        LOCALIZATION["Arabic / English Localization"]
        RTL["RTL / LTR Support"]
        ERROR["Error Handling"]
        SESSION["Session Management"]
    end
    APP --> ROUTER --> SHELL --> FEATURES
    FEATURES --> STATE
    FEATURES --> WIDGETS
    STATE --> USECASES
    USECASES --> ENTITIES
    USECASES --> REPOSITORIES
    USECASES --> SERVICES
    REPOSITORIES --> REPO_IMPL
    REPO_IMPL --> SUPABASE_DS
    REPO_IMPL --> AUTH_DS
    REPO_IMPL --> REALTIME_DS
    REPO_IMPL --> FCM_DS
    RESPONSIVE --> SHELL
    LOCALIZATION --> SHELL
    RTL --> SHELL
    ERROR --> STATE
    SESSION --> AUTH_DS
```

### 4. Backend and Data Access Architecture

Follows a user action from the Flutter UI through state and repository layers into Supabase, where database policies, operations, RPC functions, and audit records govern data changes.

```mermaid
---
title: "PulseGrid — Backend and Data Access Architecture"
---
flowchart TB
    USER["User Action"] --> UI["Flutter UI"] --> BLOC["BLoC / Cubit"] --> USECASE["Application Use Case"] --> REPO["Repository"]
    subgraph SUPABASE["Supabase Backend"]
        AUTH["Supabase Auth"]
        API["Supabase API"]
        subgraph ACCESS["Data Access Layer"]
            RLS["PostgreSQL RLS Policies"]
            CRUD["Authorized CRUD Operations"]
            RPC["Database RPC Functions"]
        end
        subgraph DB["PostgreSQL Database"]
            TABLES[("Business Tables")]
            AUDIT[("Audit Logs")]
            AGGREGATES["Progress and Status Calculations"]
        end
        EDGE["Supabase Edge Functions"]
    end
    FCM["Firebase Cloud Messaging"]
    EMAIL["Email Provider"]
    REPO --> AUTH
    REPO --> API
    API --> RLS
    RLS --> CRUD
    RLS --> RPC
    CRUD --> TABLES
    RPC --> TABLES
    RPC --> AGGREGATES
    TABLES --> AUDIT
    RPC --> AUDIT
    TABLES --> EDGE
    EDGE --> FCM
    EDGE --> EMAIL
```

### 5. Logical Database Architecture

Summarizes the main relational entities and relationships behind organization, projects, assignments, audit history, and notifications. It is a logical overview; the SQL migrations remain the source of truth for the deployed schema.

```mermaid
erDiagram
    DEPARTMENT_GROUPS ||--o{ DEPARTMENTS : contains
    ROLES ||--o{ USERS : assigned_to
    ROLES ||--o{ ROLE_PERMISSIONS : grants
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : included_in
    USERS ||--o{ USER_DEPARTMENT_MEMBERSHIPS : has
    DEPARTMENTS ||--o{ USER_DEPARTMENT_MEMBERSHIPS : includes
    CLIENTS ||--o{ PROJECTS : owns
    USERS ||--o{ PROJECTS : responsible_for
    PROJECT_STATUSES ||--o{ PROJECTS : derived_status
    PROJECT_STATUSES ||--o{ PROJECTS : override_status
    PROJECTS ||--o{ PROJECT_WORKSTREAMS : contains
    DEPARTMENTS ||--o{ PROJECT_WORKSTREAMS : assigned_to
    PROJECT_WORKSTREAMS ||--o{ EMPLOYEE_ASSIGNMENTS : contains
    USER_DEPARTMENT_MEMBERSHIPS ||--o{ EMPLOYEE_ASSIGNMENTS : assigned_through
    ASSIGNMENT_STATUSES ||--o{ EMPLOYEE_ASSIGNMENTS : defines_status
    EMPLOYEE_ASSIGNMENTS ||--o{ ASSIGNMENT_PAUSE_INTERVALS : has
    USERS ||--o{ AUDIT_LOGS : performs
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ NOTIFICATIONS : triggers
    NOTIFICATIONS ||--o{ NOTIFICATION_DELIVERIES : delivered_through
    USERS ||--o{ NOTIFICATION_PREFERENCES : configures
    WORKING_CALENDAR_SETTINGS ||--o{ HOLIDAYS : contains
    PROJECT_NUMBER_SEQUENCES {
        uuid id PK
        int sequence_year UK
        varchar prefix
        bigint current_value
    }
    USERS {
        uuid id PK
        uuid role_id FK
        varchar display_name
        varchar account_status
    }
    ROLES {
        uuid id PK
        varchar code UK
    }
    PERMISSIONS {
        uuid id PK
        varchar code UK
    }
    DEPARTMENTS {
        uuid id PK
        uuid group_id FK
        varchar code UK
    }
    USER_DEPARTMENT_MEMBERSHIPS {
        uuid id PK
        uuid user_id FK
        uuid department_id FK
    }
    CLIENTS {
        uuid id PK
        varchar normalized_name UK
    }
    PROJECTS {
        uuid id PK
        uuid client_id FK
        uuid responsible_admin_user_id FK
        varchar project_number UK
        uuid derived_status_id FK
        uuid manual_status_override_id FK
    }
    PROJECT_WORKSTREAMS {
        uuid id PK
        uuid project_id FK
        uuid department_id FK
    }
    EMPLOYEE_ASSIGNMENTS {
        uuid id PK
        uuid workstream_id FK
        uuid membership_id FK
        uuid status_id FK
        numeric workload_points
        numeric progress_percent
    }
    ASSIGNMENT_PAUSE_INTERVALS {
        uuid id PK
        uuid assignment_id FK
        timestamptz paused_at
        timestamptz resumed_at
    }
    AUDIT_LOGS {
        uuid id PK
        uuid actor_user_id FK
        varchar entity_type
        uuid entity_id
        jsonb old_value
        jsonb new_value
    }
    NOTIFICATIONS {
        uuid id PK
        uuid recipient_user_id FK
        varchar event_code
        timestamptz read_at
    }
```

### 6. Authentication and Authorization

Illustrates how authenticated identity, role, department membership, configured permissions, and server-side business rules determine whether a request is allowed and audited.

```mermaid
flowchart TB
    START(["User Opens Application"]) --> LOGIN["Login Form"] --> AUTH["Supabase Auth"] --> JWT["Authenticated JWT"] --> PROFILE["Load User Profile and Role"] --> MEMBERSHIP["Load Department Memberships"] --> REQUEST["User Requests Resource"] --> CHECK["PostgreSQL RLS Evaluation"]
    subgraph ROLES["Authorization Rules"]
        SA["Super Admin: Organization-wide Access"]
        ADMIN["Admin: Company-wide Operational Access"]
        EMP["Employee: Department-based Access"]
    end
    CHECK --> SA
    CHECK --> ADMIN
    CHECK --> EMP
    SA --> PERMISSION["Check Configured Permission"]
    ADMIN --> PERMISSION
    EMP --> PERMISSION
    PERMISSION --> VALIDATE["Validate Business Rules Server-side"]
    VALIDATE --> ALLOW["Allow Operation"]
    VALIDATE --> DENY["Reject Unauthorized Operation"]
    ALLOW --> AUDIT["Write Audit Record for Sensitive Changes"]
    ALLOW --> RESPONSE["Return Authorized Data"]
    DENY --> RESPONSE
```

### 7. Core Business Processing Flow

Shows the transaction-oriented assignment update path, including authorization, validation, audit logging, weighted progress recalculation, and derived project status.

```mermaid
flowchart TB
    START(["Assignment Change Requested"]) --> REQUEST["Receive Update Request"] --> AUTH["Validate User Identity and Role"] --> SCOPE["Check Department and Resource Access"] --> VALIDATE["Validate Business Rules"] --> INVALID{"Request Valid?"}
    INVALID -->|No| REJECT["Reject Request"]
    INVALID -->|Yes| TX["Begin Database Transaction"]
    TX --> UPDATE["Update Assignment Data"] --> AUDIT["Insert Audit Log"] --> EFFECTIVE["Calculate Effective Progress"] --> DEPARTMENT["Recalculate Department Progress"] --> PROJECT["Recalculate Project Progress"] --> STATUS["Derive Project Status"] --> COMPLETE{"All Non-deleted Assignments Completed?"}
    COMPLETE -->|Yes| COMPLETED["Project Status: Completed"]
    COMPLETE -->|No| ACTIVE{"Any Qualifying Work Started?"}
    ACTIVE -->|Yes| IN_PROGRESS["Project Status: In Progress"]
    ACTIVE -->|No| NOT_STARTED["Project Status: Not Started"]
    COMPLETED --> OVERRIDE{"Manual Override Exists?"}
    IN_PROGRESS --> OVERRIDE
    NOT_STARTED --> OVERRIDE
    OVERRIDE -->|Yes| EFFECTIVE_STATUS["Apply Manual Override"] --> COMMIT["Commit Transaction"]
    OVERRIDE -->|No| DERIVED_STATUS["Apply Derived Status"] --> COMMIT
    COMMIT --> RESULT["Return Updated Result"]
    TX -.-> ROLLBACK["Rollback Transaction"]
    ROLLBACK --> REJECT
```

### 8. Notification Architecture and Flow

Describes event-driven in-app notifications and email delivery, recipient resolution, preference checks, delivery tracking, and scheduled deadline reminders. Push delivery is shown as an integration point.

```mermaid
flowchart TB
    EVENT["Business Event"]
    subgraph EVENTS["Supported Business Events"]
        ASSIGN["Assignment Created or Assigned"]
        STATUS["Assignment Status Changed"]
        DATE["Assignment Delivery Date Changed"]
        PROJECT_DATE["Project Planned Dates Changed"]
        PROJECT_STATUS["Project Status Changed"]
        REMINDER["Deadline Reminder or Overdue"]
    end
    EVENT --> ASSIGN
    EVENT --> STATUS
    EVENT --> DATE
    EVENT --> PROJECT_DATE
    EVENT --> PROJECT_STATUS
    EVENT --> REMINDER
    PROCESS["Notification Processing"]
    ASSIGN --> PROCESS
    STATUS --> PROCESS
    DATE --> PROCESS
    PROJECT_DATE --> PROCESS
    PROJECT_STATUS --> PROCESS
    REMINDER --> PROCESS
    PROCESS --> RECIPIENTS["Resolve Recipients"]
    RECIPIENTS --> EMPLOYEE["Assigned Employee"]
    RECIPIENTS --> RESPONSIBLE["Project Responsible Admin"]
    EMPLOYEE --> DEDUPE["Deduplicate Recipients"]
    RESPONSIBLE --> DEDUPE
    DEDUPE --> PREFS["Check Notification Preferences"]
    PREFS --> CREATE["Create In-app Notification"]
    PREFS --> DELIVERY["Create Delivery Record"]
    CREATE --> INAPP["In-app Notification Center"]
    DELIVERY --> EMAIL["Email Provider"]
    DELIVERY -.-> FCM["Firebase Cloud Messaging"]
    EMAIL --> TRACK["Track Delivery Status and Errors"]
    FCM -.-> TRACK
    SCHEDULE["Scheduled Reminder Processing"] --> THREE["3 Days Before Deadline"]
    SCHEDULE --> ONE["1 Day Before Deadline"]
    SCHEDULE --> OVERDUE["After Deadline if Incomplete"]
    THREE --> PROCESS
    ONE --> PROCESS
    OVERDUE --> PROCESS
```

### 9. Data Migration Reference Flow

Reference workflow for bringing spreadsheet data into PulseGrid while preserving source values, validating relationships, reconciling exceptions, and checking results before cutover. This is a design reference, not a claim that a production migration has been executed.

```mermaid
flowchart TB
    SOURCE["Original Excel Workbook"] --> EXTRACT["Extract Source Sheets and Rows"] --> STAGING[("Migration Staging Tables")]
    STAGING --> PRESERVE["Preserve Original Values and Arabic Notes"] --> NORMALIZE["Normalize Projects, Clients and Departments"]
    NORMALIZE --> PROJECTS["Project Mapping"]
    NORMALIZE --> WORKSTREAMS["Workstream Mapping"]
    NORMALIZE --> EMPLOYEES["Employee Identity and Membership Mapping"]
    NORMALIZE --> ASSIGNMENTS["Assignment Mapping"]
    PROJECTS --> VALIDATE["Data Validation"]
    WORKSTREAMS --> VALIDATE
    EMPLOYEES --> VALIDATE
    ASSIGNMENTS --> VALIDATE
    VALIDATE --> CHECK{"Validation Passed?"}
    CHECK -->|No| EXCEPTIONS[("Migration Exception Queue")] --> REVIEW["Business Owner Review and Reconciliation"] --> STAGING
    CHECK -->|Yes| TRANSFORM["Transform and Prepare Production Records"] --> SEED["Seed Departments, Roles, Statuses and Calendar"] --> IMPORT["Import Validated Business Records"]
    IMPORT --> CROSSWALK[("Migration Crosswalk Records")]
    IMPORT --> VERIFY["Verify Counts, Relationships and Calculations"]
    CROSSWALK --> VERIFY
    VERIFY --> APPROVAL{"Business Owner Sign-off?"}
    APPROVAL -->|No| EXCEPTIONS
    APPROVAL -->|Yes| CUTOVER["Production Cutover"]
    SOURCE --> ARCHIVE["Retain Original Workbook as Read-only Archive"]
```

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
