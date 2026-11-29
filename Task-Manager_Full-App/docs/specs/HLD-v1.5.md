# Task Manager High-Level Design v1.5

**Status:** Updated for the field-removal release  
**Change marker:** `[CHANGED]` identifies changed design decisions.

## 1. Architecture overview

The application is split into a platform-independent `@tm/core` package, a React UI package, and a generated/mobile shell boundary. The UI calls core services through the application context. Core owns validation, SQLite-shaped persistence, queries, alarms, notifications, and backup. Platform adapters implement notification permission and operating-system scheduling.

## 2. Updated task data flow [CHANGED]

A Create or Edit screen collects title, category, priority, status, due date/time, checklist items, and alarms. It builds a `TaskDraft`, sends it to `TaskService`, and receives validation errors or warnings. The service cleans and validates the draft, writes the task and child records transactionally, then asks the alarm service to reschedule. The former What, Outcome, and Done when values are no longer created, transferred, validated, displayed, searched, or stored.

The read path is similarly reduced. Repository row mapping produces a `Task` containing only supported fields. Query SQL selects task columns and joins category/checklist aggregates; search predicates cover title and checklist text only. Detail screens render the task summary, checklist, and alarms without a narrative section.

## 3. Persistence and migration boundary [CHANGED]

Schema version 2 is the field-free schema. A new database creates version 2 directly. A version 1 database runs three narrowly scoped `ALTER TABLE task DROP COLUMN` statements inside the existing initialization transaction. Foreign-key child tables remain unchanged, so their task relationships and rows are preserved. The user version is set to 2 only after the migration succeeds. No dependency, SDK, or architecture change is involved.

Backup export is generated from the repository's current task shape, so removed properties cannot leak into new JSON. Import validates supported fields and ignores unknown keys, which allows a legacy payload containing the removed keys to be imported without recreating them.

## 4. UI and information design [CHANGED]

The task form keeps the existing grid and checklist structure but removes the three large narrative controls, eliminating their associated vertical gaps and error slots. The detail screen removes the narrative definition list, allowing supported task information to align directly with the checklist and alarm sections. User-facing errors remain short and actionable. Developer-oriented identifiers, raw payloads, stack traces, and internal status codes are not part of the task screens; technical details remain in logs or diagnostics outside the normal UI.

## 5. Permission lifecycle [CHANGED]

When a task with an alarm is saved, core commits the task first. If the notifier reports a promptable permission state, the UI presents a short explanation and then invokes the platform request. If the user declines, the task remains saved and navigation continues normally. App visibility and settings refresh paths re-check permission and reschedule supported alarms. The flow is idempotent and does not assume that Android permission behavior is identical across API levels.

## 6. Verification and deployment boundary

The repository provides `npm run typecheck` and `npm run build`. The test harness uses Node's `DatabaseSync`, which is unavailable in the current runtime; this is reported as an environment limitation rather than masked as a product pass. There is no checked-in Gradle project or manifest in this checkout, so native Android compilation must be verified by the existing GitHub Actions workflow after publication.
