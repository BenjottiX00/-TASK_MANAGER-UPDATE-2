# Task Manager Code Breakdown

## 1. The problem

The task manager used three narrative fields—What, Outcome, and Done when—in its form, data model, database, search, backup, and detail screen. The fields were no longer wanted, but removing only the visible inputs would have left stale database columns, stale TypeScript properties, broken search assumptions, and confusing backup behavior. The release also needed to preserve the checklist requirement, avoid duplicate saves, and request notification permission at a sensible moment.

## 2. The solution in plain English

The fix removes the three fields as one vertical slice. The form stops collecting them. The draft and task types stop describing them. Validation stops processing them. The repository stops inserting, updating, and reading them. Search stops querying them. Detail stops displaying them. New backups omit them, while old payloads with extra keys are safely ignored. Existing databases migrate from version 1 to version 2 by dropping exactly those columns.

The implementation does not redesign the app. It preserves the existing service boundaries, checklist rules, alarm behavior, save protection, and permission recovery behavior.

## 3. System flow

```text
Create/Edit screen
        |
        v
Reduced TaskDraft
        |
        v
cleanDraft -> validateTaskDraft
        |
        v
TaskService transaction
   |                 |
   v                 v
SQLite task      checklist + alarms
        |
        v
Queries -> list/detail/search -> React screens
```

For an existing database, startup follows this path:

```text
Open database -> read user_version
  version 0: create field-free schema
  version 1: drop three legacy columns
  version 2: continue normally
```

## 4. User flow

A user selects **New task**, enters a title, chooses a category, priority, and status, optionally adds a due date and alarms, and enters at least one checklist step. Selecting **Save task** validates the supported fields and writes them. If an alarm was saved and notification permission is promptable, the app explains why notifications are useful and then shows the system prompt. Choosing **Not now** does not undo the task. The user can edit the task later without seeing the removed fields.

## 5. File-by-file breakdown

### Domain and rules

`packages/core/src/domain/types.ts` is the contract shared by services and UI. `TaskDraft` now describes only supported inputs. `packages/core/src/domain/constants.ts` holds limits and schema version 2; the old narrative aggregate limit is gone. `packages/core/src/validation/task.ts` cleans and validates title, category, dates, checklist, and alarms.

### Storage and startup

`packages/core/src/data/schema.ts` contains the legacy v1 shape and the new v2 shape. Keeping v1 in source makes the migration explicit without using it for new databases. `packages/core/src/core.ts` chooses the right initialization path and updates `PRAGMA user_version` only after the transaction succeeds.

### Persistence and business services

`packages/core/src/data/repos.ts` converts SQLite rows to `Task` objects and writes reduced task records. `packages/core/src/services/taskService.ts` coordinates validation, task persistence, checklist persistence, and alarm rescheduling. `packages/core/src/services/queries.ts` builds list/detail/search queries; title and checklist text are the only search content fields. `packages/core/src/services/backup.ts` validates supported backup data, ignores unknown legacy keys, and writes only supported columns during import.

### Screens and user experience

`packages/ui/src/screens/TaskForm.tsx` owns the form state and no longer creates state variables or controls for the removed fields. `packages/ui/src/screens/TaskDetail.tsx` no longer renders the narrative definition list. The existing save latch prevents two rapid submissions. `packages/ui/src/components/ui.tsx` uses explicit non-submit modal buttons so a permission dialog cannot accidentally submit the surrounding form.

### Tests

`packages/core/test/validation.test.ts` proves the reduced draft is valid and contains none of the removed keys. `packages/core/test/core.test.ts` covers field-free create/edit, export omission, import compatibility, and the unchanged checklist/alarm flows. The runtime test harness limitation is environmental: this sandbox's Node runtime does not provide `DatabaseSync`.

## 6. UI cleanup and alignment fixes

Removing the three text areas also removes their labels and error slots, so the form's supported controls move upward without empty narrative gaps. The detail page no longer reserves a definition-list block for unsupported content. The affected form uses the existing two-column grid for category, priority, status, due date, and due time, while checklist rows retain their existing aligned controls. Developer-facing raw identifiers, JSON payloads, stack traces, and internal status codes are not rendered in the task UI.

## 7. Software-engineering process

The work followed a narrow diagnosis-to-proof process. First, the repository was inspected and the complete-removal scope was traced across UI, types, validation, SQL, backup, tests, and startup migration. Second, changes were made on a dedicated `fix/` branch without changing dependencies or SDK files. Third, typecheck and production build were run, the SQLite migration was exercised directly with foreign-key child rows, and the test limitation was recorded instead of hidden. Documentation was updated after the implementation so the SRS, HLD, and LLD describe the same behavior.

## 8. Defense Q&A

**Why remove the fields from every layer instead of hiding the inputs?** Hiding only the inputs would leave stale API contracts, storage columns, search behavior, and backup data. A vertical-slice removal prevents those inconsistencies.

**How is old user data protected?** The migration drops only the three obsolete columns. Task IDs, titles, categories, statuses, dates, checklist items, alarms, settings, and widget layout remain in their existing tables.

**Why is `SCHEMA_V1` still present in source?** It documents the old on-device shape and makes the version-1-to-version-2 migration auditable. New databases use `SCHEMA_V2`.

**What happens to an old backup containing the three keys?** The parser reads the supported keys and ignores unknown extras. Import writes only the reduced task columns, so the fields do not come back.

**Why is the checklist still required?** The user asked to remove only the three narrative fields. The checklist is an existing requirement and remains unchanged.

**Why does the app explain notification permission first?** A short contextual explanation makes the system prompt understandable. If the user denies it, the task is already saved and the app continues safely.

**Why is there no Android Gradle result here?** This checkout has no checked-in native Android project, manifest, or Gradle wrapper. The existing GitHub Actions workflow is the appropriate native build boundary.
