# Task Manager Low-Level Design v1.5

**Status:** Updated for the field-removal release  
**Change marker:** `[CHANGED]` identifies changed implementation details.

## 1. Core types and validation [CHANGED]

`packages/core/src/domain/types.ts` defines `Task` and `TaskDraft` without `what`, `outcome`, or `doneWhen`. `FieldErrors` contains only supported validation keys. `packages/core/src/validation/task.ts` cleans title, dates, checklist, and alarms; it no longer cleans or validates narrative text. The obsolete aggregate description constant is removed from `domain/constants.ts`.

## 2. SQLite schema [CHANGED]

`SCHEMA_V1` remains in the source solely as the legacy shape needed to document and identify existing files. `SCHEMA_V2` creates the same category, task, checklist, alarm, notification, settings, widget, and index structures, but the task table contains only:

```text
id, category_id, title, priority, status,
due_date, due_time, created_at, modified_at
```

`TaskManagerCore.init()` reads `PRAGMA user_version`. Version 0 creates `SCHEMA_V2` and defaults. Version 1 runs the following statements in the existing transaction:

```sql
ALTER TABLE task DROP COLUMN what;
ALTER TABLE task DROP COLUMN outcome;
ALTER TABLE task DROP COLUMN done_when;
```

The version is then set to 2. The migration does not touch child tables or supported columns.

## 3. Repository and service implementation [CHANGED]

`packages/core/src/data/repos.ts` maps only the version 2 task columns and uses reduced INSERT and UPDATE statements. `packages/core/src/services/taskService.ts` passes the reduced draft to the repository. `packages/core/src/services/queries.ts` searches `t.title` and checklist item text only. `packages/core/src/services/backup.ts` exports the current task record and imports only supported properties; unknown legacy properties are ignored.

## 4. UI implementation [CHANGED]

`packages/ui/src/screens/TaskForm.tsx` owns only supported form state and sends the reduced draft. `TaskDetail.tsx` no longer renders a narrative definition list. The earlier save latch and explicit modal button types remain in place because they protect duplicate submission and accidental form submission. The permission explanation remains just before the system request and the denial path navigates without throwing.

## 5. Test design [CHANGED]

Validation tests assert that a reduced draft is valid and has none of the removed keys. Core tests create and edit a field-free task, assert that query results do not expose removed properties, verify exports omit them, and verify imports ignore legacy extra keys. Existing checklist, alarm, category, backup transaction, and UI behavior tests remain in place. The full suite currently cannot execute in this environment because the Node runtime does not expose `DatabaseSync`; typecheck and production build are passing.

## 6. Changed-file inventory

The implementation change is intentionally narrow: core constants/types/schema/repositories/validation/services/tests, the task form/detail UI, and the existing permission/save-regression files. No build manifest, dependency version, Gradle file, SDK version, or unrelated architecture was changed.
