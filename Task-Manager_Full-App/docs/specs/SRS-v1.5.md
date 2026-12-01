# Task Manager Software Requirements Specification v1.5

**Status:** Updated for the field-removal release  
**Change marker:** `[CHANGED]` identifies requirements changed from the previous SRS baseline.

## 1. Purpose and scope

Task Manager is an offline-first task, checklist, category, alarm, notification, and backup application. It stores task data locally and provides a responsive phone/tablet interface. This release is limited to removing the three narrative fields formerly named **What**, **Outcome**, and **Done when**, plus the related data, search, backup, migration, permission, and UI cleanup needed to keep the application consistent.

## 2. Functional requirements

### 2.1 Tasks

- **TM-SRS-010:** A task has a title, category, priority, status, optional due date/time, checklist, and optional alarms.
- **TM-SRS-011:** Title length is 3–100 characters.
- **TM-SRS-012 [CHANGED]:** Create and Edit forms contain no What, Outcome, or Done when controls.
- **TM-SRS-013 [CHANGED]:** The task model, validation result, task service, repository mapping, and detail view contain no narrative-field properties.
- **TM-SRS-014 [CHANGED]:** A task is valid when its title, category, checklist, dates, and alarms satisfy their existing rules; no aggregate narrative-length rule applies.
- **TM-SRS-015:** The checklist remains required and supports 1–50 items, each 1–200 characters.

### 2.2 Search and detail

- **TM-SRS-040 [CHANGED]:** Search matches task titles and checklist text. It does not query removed narrative columns.
- **TM-SRS-041 [CHANGED]:** Task detail displays supported task data, checklist, alarms, and status information without the removed narrative block.

### 2.3 Backup and migration

- **TM-SRS-070 [CHANGED]:** New JSON and CSV exports omit the removed fields.
- **TM-SRS-071 [CHANGED]:** Import accepts the current field-free task shape. Extra legacy What, Outcome, or Done when keys are ignored rather than persisted.
- **TM-SRS-072 [CHANGED]:** Existing database version 1 files migrate to version 2 by dropping only the three narrative columns; all other task, checklist, alarm, category, settings, and widget data is preserved.
- **TM-SRS-073:** Import remains transactional: invalid data changes nothing.

### 2.4 Permissions and alarms

- **TM-SRS-120:** A due date creates the existing default at-due alarm behavior.
- **TM-SRS-130 [CHANGED]:** Notification permission is requested at the first saved alarm when the operating system reports a promptable state. The app explains the purpose immediately before the system prompt.
- **TM-SRS-131 [CHANGED]:** Denial is handled without a crash. The task remains saved, the user can continue using the app, and rescheduling/status recovery occurs on later app visibility or settings refresh.
- **TM-SRS-132:** System-specific permission settings are not represented by raw status codes or developer-facing diagnostics in the user interface.

## 3. Quality requirements

- The core package remains platform-independent.
- Existing checklist, alarm, notification, category, and backup behavior remains unchanged except where required by the field removal.
- The UI must not expose raw database IDs, JSON payloads, stack traces, or internal status codes to ordinary users.
- The implementation must not require a Gradle or SDK change; this repository does not contain a checked-in native Android project.

## 4. Acceptance checklist

1. The three narrative fields are absent from Create, Edit, Detail, model, validation, persistence, query, backup, and tests.
2. A version 1 database migrates while preserving supported data.
3. Field-free export/import works and legacy extra keys are ignored.
4. Checklist requirement remains unchanged.
5. Permission prompts are contextual and denial is graceful.
6. Typecheck and production build pass; test limitations are reported honestly.
