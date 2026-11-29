# FluxFlow Database and Architecture Blueprint

This reference summarizes the database schema and application flow represented by the current migrations and code. The migrations in `database/migrations/` are the source of truth when this document and the implementation differ.

## Database configuration

- **Development:** The checked-in local environment configuration selects MariaDB. Laravel also provides a MySQL connection in `config/database.php`.
- **Tests:** `phpunit.xml` configures an in-memory SQLite database. Test data is isolated from the local development database.
- **Configuration:** Set connection details through the `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD` environment variables. Keep credentials in the environment, not in documentation or source control.
- **Schema changes:** Create and apply Laravel migrations with `php artisan migrate`. Do not edit an already-deployed schema manually; commit a migration so environments can be updated consistently.

## Entity relationship overview

```mermaid
erDiagram
    USERS ||--o{ PROJECTS : owns
    PROJECTS ||--o{ TASKS : contains
    USERS o|--o{ TASKS : "assigned to"
    USERS ||--o{ TASK_USER : collaborates
    TASKS ||--o{ TASK_USER : has
    TASKS ||--o{ TASK_INVITATIONS : receives
    USERS ||--o{ TASK_INVITATIONS : invites
    PROJECTS ||--o{ ATTACHMENTS : may_have
    TASKS ||--o{ ATTACHMENTS : may_have
    USERS ||--o{ NOTIFICATIONS : receives
```

`attachments` and `notifications` use Laravel polymorphic relationships. Their owner is recorded by a type and ID pair, rather than a conventional foreign key.

## Application tables

| Table | Purpose and important data | Relationships and constraints |
|---|---|---|
| `users` | User accounts; email verification, password, profile photo, admin flag, optional two-factor data, and API-key fields. User records support soft deletion. | Email is unique. `api_key_hash` is unique; the API key itself is encrypted by the Eloquent model. |
| `projects` | User-owned project containers with title, optional icon and color, priority, order, archive timestamp, and soft deletion. | `user_id` references the owner. Indexed by `(user_id, sort_order)` and `archived_at`. |
| `tasks` | Work items with title, optional description, status, priority, ordering, due date, optional effort score, optional assignee, and soft deletion. | `project_id` cascades on hard delete of its project. `assigned_to` becomes null when its user is hard-deleted. Indexed for project board ordering, assignee/status, and due date. |
| `task_user` | Task collaboration pivot, including the collaborator role and timestamps. | Unique `(task_id, user_id)` pair. Both foreign keys cascade on hard delete. Role defaults to `collaborator`. |
| `task_invitations` | Invitations to collaborate on a task, with inviter, email, token, expiry, and accepted/declined timestamps. | Task and inviter foreign keys cascade on hard delete. Token is unique; `(task_id, email)` is unique; email is indexed. |
| `attachments` | File metadata (`file_path`, `file_name`, `file_size`) for supported attachable records. Attachment rows support soft deletion. | Polymorphic `attachable_type` / `attachable_id`; there is no conventional foreign key to the attached record. |
| `notifications` | Laravel database notifications, including payload, recipient, and read timestamp. | UUID primary key and polymorphic `notifiable_type` / `notifiable_id`. |

### Framework support tables

Laravel migrations also define `password_reset_tokens`, `sessions`, `cache`, `cache_locks`, `jobs`, `job_batches`, `failed_jobs`, and the `migrations` repository. These support framework-managed authentication, sessions, cache, queue tracking, and schema versioning.

## Domain values and lifecycle

- **Project/task priority:** `low`, `medium`, or `high`; defaults to `medium`.
- **Task status:** `todo`, `doing`, `review`, or `done`; defaults to `todo`.
- **Ordering:** Projects and tasks have integer `sort_order` values used to persist user-defined ordering.
- **Project archive:** `archived_at` marks archive state independently of soft deletion.
- **Soft deletion:** Users, projects, tasks, and attachments use Laravel soft deletes. Foreign-key cascades apply to hard deletion, not to a soft-delete update.
- **Task assignment:** A task can be unassigned. Deleting its assignee leaves the task and clears `assigned_to`.
- **Collaboration:** `task_user` stores task-level collaborators. The `role` column currently defaults to `collaborator`.
- **Invitations:** A unique token identifies an invitation; `accepted_at`, `declined_at`, and `expires_at` represent its outcome and validity.
- **API credentials:** A user's API key is encrypted for application-side access and a SHA-256 hash is used for lookup. Do not log or publish the plaintext key.

## Architecture blueprint

### Web application

```text
Browser (Blade, Alpine.js, SortableJS)
    -> Livewire components (app/Livewire/)
    -> Action classes (app/Actions/)
    -> Eloquent models (app/Models/)
    -> Configured database connection
```

Livewire components handle interactive screens and user actions. Action classes hold reusable business operations, while Eloquent models define persistence, relationships, casts, and query scopes. Policies and visibility scopes enforce project and task access.

### API

```text
API client
    -> /api/v1 routes
    -> API authentication and resource controllers
    -> scoped project/task binding and authorization
    -> shared Eloquent models
    -> Configured database connection
```

The API exposes project and nested task resources, plus home-summary endpoints. Clients authenticate with a bearer API key or the `X-API-Key` header. Task lookup is scoped to its project; project lookup is scoped to the authenticated user.

### Core access relationships

- A user owns projects through `projects.user_id`.
- A project contains tasks through `tasks.project_id`.
- A task may have one assigned user through `tasks.assigned_to`.
- Tasks and collaborating users are related many-to-many through `task_user`.
- A task invitation belongs to a task and the user who sent it.
- Attachments can belong to projects or tasks through the polymorphic attachment relation.

For the broader feature scope and UI plan, see [fluxflow-project-plan.html](./fluxflow-project-plan.html).
