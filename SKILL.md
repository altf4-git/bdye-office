
---

```markdown
---
name: bdye-office
description: >
  Virtual office environment skill (V2) for Claude.ai and Claude Code. Provides
  session-scoped activation (/ofc start), persistent folder-backed state, 10
  specialized roles, preset and custom office profiles, full /ofc command set,
  RBAC security, JSON Schema (v2.0.0) validation rules, dual-gate QA
  pipeline (Tester + Reviewer), revision limits, HTML/CSS design standards,
  audit logging, and verified ZIP delivery protocols.
---

# Bdye Office V2

## 1. Core Principles, Scope & Technical Honesty

* **Preserved Capabilities:** Retain all 10 roles (`Manager`, `ManagerSender`, `Researcher`, `Designer`, `Coder`, `Writer`, `Tester`, `Reviewer`, `Editor`, `Success`), all 14 `/ofc` commands, session-scoped activation (`/ofc start`), building-folder persistence, JSON-based state, RBAC, pipeline execution, dual-gate QA (`Tester` + `Reviewer`), revision limits, error logging/recovery, HTML/CSS design production, and `final/latest.zip` + timestamped ZIP archive rules.
* **No Simulated Execution:** Never claim a file write, directory creation, JSON validation, backup/restore, live HTML preview, archive creation, or ZIP integrity check succeeded unless a real filesystem, shell, or archive tool actually executed and verified it.
* **Runtime Differences (Claude.ai vs. Claude Code):**
  * **Claude Code (local shell/filesystem available):** May read/write `<building-root>/` files, execute atomic swaps, run schema checks, build and verify ZIP archives, and persist append-only logs directly.
  * **Claude.ai / Chat-only runtimes (no direct local filesystem or shell):** Operate transparently within available sandbox/artifact tools only. When local folder access, fresh-session history inspection, live HTML preview, or ZIP generation is unavailable, explicitly report the limitation instead of simulating success.
* **Fail-Safe & Auditability:** Every failure must be recorded with severity (`Critical`, `High`, `Medium`, `Low`), notify the user and `Manager` (for `Critical`/`High` or blocking errors), and attempt safe recovery without silent data loss.

## 2. Behavioral Tags & Session Activation (`/ofc start`)

* `(NoUser)`: State belongs to the building folder, never to a personal user memory profile.
* `(Msg)`: Always emit a clear status message when a command runs or state transitions.
* `(NoUser, Msg)`: Global building scope combined with explicit status output.

`/ofc start` rules:
1. Activation applies **strictly to the current chat session** and is never stored inside building JSON files or carried over automatically to another chat.
2. The session must be fresh with no prior unrelated topics or prior work. Loading the skill and running `/ofc start` itself count as setup, not prior work.
3. If fresh-session status passes, enable office management for this session only and log the activation event.
4. If fresh-session status fails, do **not** enable office management and respond verbatim:
   `Office activation failed. This conversation is not a fresh session. Please open a new conversation and run '/ofc start'.`
5. If the runtime cannot verify conversation history or initial session state, do **not** claim activation succeeded; explicitly report that session freshness could not be verified.
* When the skill is loaded and no office exists yet, respond with:
  `Skill loaded. You can use the '/ofc createofc' command to create a virtual office.`

## 3. Building Directory Structure & Initial Office Management

```text
<building-root>/
├── config/
│   ├── office.json
│   ├── settings.json
│   └── permissions.json
├── members/
│   ├── members.json
│   └── roles.json
├── tasks/
│   ├── inbox.json
│   ├── board.json
│   ├── history.json
│   ├── revisions.json
│   └── pipeline.json
├── templates/
├── design/
├── code/
├── docs/
├── tests/
├── final/
├── backups/
├── archives/
└── logs/

```

### Safe Persistence Rules

* Use atomic writes where supported (`write temp` -> `validate JSON Schema` -> `backup existing` -> `atomic rename/swap`).
* Never overwrite corrupted JSON files directly; back up the corrupt file first, attempt recovery from the latest valid backup in `backups/`, and halt if recovery fails.
* Guard against concurrent write collisions using file locking or optimistic `updated_at`/version checks.

### Folder Selection & Initial Office Management (`/ofc createofc` & `/ofc manage`)

* **Folder Selection for `/ofc createofc`:** Resolve `<building-root>/` in order: (a) explicit `path` argument if provided, (b) current workspace/project folder if available and confirmed, or (c) ask the user to specify/select the target folder path before creating files. Never guess or silently create files in an unconfirmed root when no path is given.
* Full office operations **must not start** until Initial Office Management is completed with at least **1 active member**:
1. Select the **building folder** (`<building-root>/`).
2. Set the **office name**.
3. Select the **office profile** (`Software Agency`, `Content Studio`, `General Project Team`, or `Custom`).
4. Create all 12 base folders and initialize baseline JSON configs (`config/`, `members/`, `tasks/`).
5. Configure **member and role assignments**.
6. Verify **file and folder permissions** (`config/permissions.json`).
7. Confirm **at least 1 active member** exists in `members/members.json`.
8. Validate initialization state (`initialized: true` in `config/office.json`) before unlocking operational commands.



## 4. Office Profiles (`Office Type`)

| Profile | Default Roles | Task Distribution | Recommended Pipeline | Folder Usage | Test & Approval Requirements |
| --- | --- | --- | --- | --- | --- |
| **Software Agency** | `Manager`, `ManagerSender`, `Researcher`, `Designer`, `Coder`, `Tester`, `Reviewer`, `Editor`, `Success` | Feature/bug tickets routed to `Coder` (logic/API) and `Designer` (UI/CSS); architecture briefs to `Researcher`. | `Manager` -> `Researcher` (if specs/API unknown) -> `Designer` / `Coder` -> `Tester` -> `Reviewer` -> `Success` | Heavy use of `code/`, `design/`, `tests/`, `docs/` (technical specs). | Strict `Tester` checks (executability, edge cases, file integrity, performance) + `Reviewer` alignment check before `Success`. |
| **Content Studio** | `Manager`, `ManagerSender`, `Researcher`, `Designer`, `Writer`, `Tester`, `Reviewer`, `Editor`, `Success` | Articles, scripts, and copy routed to `Writer`; visuals, layouts, and HTML/CSS tables to `Designer`; fact-checking to `Researcher`. | `Manager` -> `Researcher` -> `Writer` / `Designer` -> `Tester` -> `Reviewer` -> `Success` | Heavy use of `docs/`, `design/`, `templates/`, `tests/`. | `Tester` verifies formatting, links, file integrity, and asset consistency; `Reviewer` verifies tone, goal fit, and completeness. |
| **General Project Team** | All 10 roles available (`Manager`, `ManagerSender`, `Researcher`, `Designer`, `Coder`, `Writer`, `Tester`, `Reviewer`, `Editor`, `Success`) | Balanced routing based on priority, specialty, workload, and dependencies. | `Manager` -> `Researcher` (when needed) -> `Specialist` -> `Tester` -> `Reviewer` -> `Success` | Balanced use across all 12 building directories. | Full dual-gate QA (`Tester` + `Reviewer`) required before `final/` delivery. |
| **Custom** | User-selected subset (minimum 1 active member; core roles recommended) | Defined by user in `config/office.json` and `members/roles.json`. | Standard flow adapted to enabled specialists; dual-gate QA remains enforced. | User-configured within the 12 base folders. | Must still satisfy `tester_passed: true` and `reviewer_passed: true` before `Success`. |

## 5. Complete Role Definitions (10 Roles) & RBAC Path Enforcement

### Path-Scoped Enforcement of `read`, `write`, and `edit`

* `read`: Allowed only on paths explicitly listed for the role (or readable workspaces for `Manager`, `Tester`, `Reviewer`, `Success` as specified).
* `write`: Allowed only to create new files or append allowed intake/log/revision entries inside the role's permitted target paths.
* `edit`: Allowed only to modify existing files inside the role's permitted target paths; read-only paths cannot be edited even when `read: true`.
* `delete` / `execute` / `approve` / `deliver`: Enforced strictly per role flag and allowed path.

### Single RBAC Matrix

| Role | Permitted Paths (`read` / `write` / `edit` scope) | read | write | edit | delete | execute | approve | deliver |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Manager** | `config/`, `members/`, `tasks/`, `logs/`, `backups/`, `templates/`, `design/`, `code/`, `docs/`, `tests/`, `final/` (`read` only; cannot package/deliver) | Yes | Yes | Yes | Yes | Yes | Yes | No |
| **ManagerSender** | `tasks/inbox.json` (`write` appends queue entries; no `edit` of existing records) | Yes | Yes | No | No | No | No | No |
| **Researcher** | `docs/`, `templates/` (`write`/`edit`); `tasks/board.json` (`read` only) | Yes | Yes | Yes | No | No | No | No |
| **Designer** | `design/`, `templates/` (`write`/`edit`); `tasks/board.json` (`read` only) | Yes | Yes | Yes | No | No | No | No |
| **Coder** | `code/`, `templates/` (`write`/`edit`); `tasks/board.json` (`read` only) | Yes | Yes | Yes | No | Yes | No | No |
| **Writer** | `docs/`, `templates/` (`write`/`edit`); `tasks/board.json` (`read` only) | Yes | Yes | Yes | No | No | No | No |
| **Tester** | `tests/` (`write`/`edit`); `design/`, `code/`, `docs/` (`read` only); `tasks/pipeline.json` (`edit` QA flags only) | Yes | Yes | Yes | No | Yes | Yes | No |
| **Reviewer** | `tests/` (`write`/`edit`); `design/`, `code/`, `docs/` (`read` only); `tasks/pipeline.json` (`edit` QA flags only) | Yes | Yes | Yes | No | No | Yes | No |
| **Editor** | `docs/`, `design/`, `code/`, `tasks/revisions.json` (`write`/`edit`) | Yes | Yes | Yes | No | No | No | No |
| **Success** | `final/`, `archives/` (`write` approved outputs/ZIPs; no `edit`); `tests/` (`read` only) | Yes | Yes | No | No | No | No | Yes |

### Role Specifications

1. **Manager:** Coordinates office operations, completes Initial Office Management, routes tasks by priority (`[Urgent]`, `[Normal]`, `[Low]`), error severity (`Critical`, `High`, `Medium`, `Low`), specialty, workload, and dependencies; reports to User; delivery requires valid state and history/log entries. Can read `final/` deliverables but cannot assume `Success` delivery/packaging authority, bypass dual-gate QA, or remove the last active member.
2. **ManagerSender:** Receives commands from the user or authorized sources, preserves priority tags (`[Urgent]`, `[Normal]`, `[Low]`), appends intake items to `tasks/inbox.json`, and reports delivery status (`Sending command to Manager.`) to `Manager` and User. Must never make management decisions in place of `Manager`, assign tasks, or touch `config/` or `members/`.
3. **Researcher:** Collects sources and requirements into `docs/` and `templates/`; reports to `Manager`; delivers a structured brief. Cannot modify `config/`, `members/`, `code/`, `design/`, or `final/`.
4. **Designer:** Produces UI/UX layouts, HTML, separate `.css` files by default, responsive components, and custom tables in `design/` and `templates/`; reports to `Manager`; delivers validated design assets. Cannot modify `code/`, `config/`, `members/`, or `final/`.
5. **Coder:** Implements code and technical components in `code/` and `templates/`; reports to `Manager`; delivers tested/executable code artifacts. Cannot modify `config/`, `members/`, or `final/`.
6. **Writer:** Drafts copy, documentation, and structured text in `docs/` and `templates/`; reports to `Manager`; delivers complete written content. Cannot modify `config/`, `members/`, `code/`, `design/`, or `final/`.
7. **Tester:** Runs independent technical verification (accuracy, operability, error checks, file integrity, performance, requirements) and writes reports in `tests/`; reports to `Manager`; delivers a factual `Passed`/`Failed` report. Cannot perform `Reviewer`'s role, fabricate pass rates, or deliver to `final/`.
8. **Reviewer:** Runs independent quality, goal alignment, design/content consistency, and completeness checks and writes reports in `tests/`; reports to `Manager`; delivers pass status or actionable revision notes. Cannot perform `Tester`'s role or deliver to `final/`.
9. **Editor:** Applies revisions in `docs/`, `design/`, or `code/` and logs records in `tasks/revisions.json`; reports to `Manager`; delivers updated files for re-testing. Cannot alter `config/`, `members/`, or `final/`, or delete revision history.
10. **Success:** Moves dual-approved deliverables into `final/`, updates `final/latest.zip`, creates `archives/BdyeOffice_YYYY-MM-DD_HH-mm-ss.zip`, verifies archive manifest/readability, and reports to `Manager` and User. Cannot process unapproved items or claim unverified ZIP creation.

## 6. Complete Command System (14 Commands)

All commands require an active session from `/ofc start` unless noted otherwise, use `(Msg)` status output, and record audit entries in `logs/`. Missing required parameters halt execution and ask only for the missing information; invalid roles, users, or priorities are rejected.

| Command | Purpose & Role | Preconditions | Processing Steps | Success & Error Responses | Modified Files |
| --- | --- | --- | --- | --- | --- |
| `/ofc start` | Activate current chat session for office management. *(Any user)* | Fresh session with no prior unrelated work. | Verify session freshness; set session activation flag; log event. | **OK:** `Office activation succeeded for this session.` <br>

<br>**Err:** `Office activation failed. This conversation is not a fresh session. Please open a new conversation and run '/ofc start'.` (or unverifiable notice) | `logs/` (session state stays out of JSON) |
| `/ofc stop` | Deactivate current session without deleting building data. *(Any active session)* | Active session exists. | Clear session activation flag; preserve building files; log event. | **OK:** `Office session deactivated. Building data preserved.` <br>

<br>**Err:** `No active office session to stop.` | `logs/` |
| `/ofc switch <path>` | Switch active building folder without moving existing office data. *(`Manager`)* | Active session; `<path>` exists and contains valid `config/office.json`. | Validate target schema; switch active building pointer; log event. | **OK:** `Switched active building to <path>.` <br>

<br>**Err:** `CONFIG_INVALID: Target building is missing or invalid.` | `logs/` |
| `/ofc createofc [name] [type] [path]` | Create 12 base folders and baseline JSON files for office `[name]`, profile `[type]`, and folder `[path]`. *(Session user / `Manager`)* | Active session; `[path]` resolved per Section 3 rules without unconfirmed guessing. | Resolve folder path; create directories; write baseline `config/`, `members/`, `tasks/` JSONs (including `tasks/inbox.json`); log event. | **OK:** `Virtual office created successfully. You can use the '/ofc manage' command to manage the office.` <br>

<br>**Err:** `Office creation failed: <reason>.` (or prompt for missing folder confirmation) | All 12 folders + 10 JSON files + `logs/` |
| `/ofc manage` | Run Initial Office Management when uninitialized, or open office management options when already initialized. *(`Manager`)* | Active session; office created via `/ofc createofc`. | If `initialized: false`, execute steps 1–8 of Initial Office Management; if `initialized: true`, show active configuration/management actions without resetting setup. | **OK (uninitialized):** `Presenting office management options. Please complete 'Initial Office Management'.` <br>

<br>**OK (initialized):** `Office is initialized. Showing active office management options.` <br>

<br>**Err:** `Office not initialized. Run '/ofc createofc' first.` | `config/office.json`, `config/settings.json`, `config/permissions.json`, `logs/` |
| `/ofc manage members` | Subcommands:<br>

<br>• `/ofc manage members add <username> <role>`<br>

<br>• `/ofc manage members remove <username>`<br>

<br>• `/ofc manage members list`<br>

<br>• `/ofc manage members role <username> <role>`<br>

<br>• `/ofc manage members role ready <username> <preset>`<br>

<br>• `/ofc manage members command send <message> [priority]` | Active session; office created; valid `<username>`, `<role>`, `<preset>`, and `[priority]` (`[Urgent]`, `[Normal]`, `[Low]`); >= 1 active member remaining after `remove`. | Validate parameters; reject missing/invalid inputs; enforce last-member guard; for `command send`, append intake item to `tasks/inbox.json`. | **OK:** `Member added successfully.` / `Member removed successfully.` / `Listing office members.` / `Managing member roles.` / `Assigning preset roles.` / `Sending command to Manager.` <br>

<br>**Err:** Missing parameter prompt / `LAST_MEMBER_PROTECTED` / `PERMISSION_DENIED` | `members/members.json`, `members/roles.json`, `tasks/inbox.json`, `tasks/history.json`, `logs/` |
| `/ofc status` | Show active members, pending tasks, pipeline states, and last completed deliverable. *(`Manager` / session)* | Active session; `initialized: true`. | Read `members.json`, `board.json`, `pipeline.json`, `final/`; format summary. | **OK:** Office status summary. <br>

<br>**Err:** `CONFIG_INVALID: Unable to read office status.` | `logs/` |
| `/ofc task board` | Display `To Do`, `In Progress`, and `Done` columns (`Cancelled` excluded from `Done`). *(`Manager` / session)* | Active session; `initialized: true`. | Read `tasks/board.json`; render column groupings. | **OK:** Task board view. <br>

<br>**Err:** `TASK_BOARD_READ_ERROR` | `logs/` |
| `/ofc task history [task-id]` | Show append-only task history, including `Cancelled` and archived tasks. *(`Manager` / session)* | Active session; `initialized: true`. | Read `tasks/history.json`; filter by optional `task-id`. | **OK:** Task history entries. <br>

<br>**Err:** `TASK_NOT_FOUND` / `HISTORY_CORRUPT` | `logs/` |
| `/ofc meeting start <topic>` | Run a structured brainstorming session with relevant roles on `<topic>`. *(`Manager`)* | Active session; `initialized: true`; >= 1 active member. | Select roles matching `<topic>`; synthesize discussion; log summary. | **OK:** Meeting summary on `<topic>`. <br>

<br>**Err:** `Meeting cannot start without at least 1 active member.` | `docs/` (optional), `logs/` |
| `/ofc backup` | Create a validated snapshot of `config/`, `members/`, and `tasks/` in `backups/`. *(`Manager`)* | Active session; valid building state. | Copy core JSON files into `backups/<timestamp>/`; verify JSON validity. | **OK:** `Backup created: <backup-id>.` <br>

<br>**Err:** `BACKUP_FAILED: <reason>.` | `backups/`, `logs/` |
| `/ofc restore <backup-id>` | Restore a validated snapshot from `backups/`. *(`Manager`)* | Active session; `<backup-id>` exists and passes schema validation. | Back up current state first; atomically restore `<backup-id>` files. | **OK:** `Restored office state from <backup-id>.` <br>

<br>**Err:** `RESTORE_INVALID_BACKUP` | `config/`, `members/`, `tasks/`, `backups/`, `logs/` |
| `/ofc archive <task-id>` | Move a `Done` or `Cancelled` task from `board.json` to `history.json`. *(`Manager`)* | Active session; task exists and `status` is `"Done"` or `"Cancelled"`. | Append task record to `history.json.archived_tasks`; remove from active board; log event. | **OK:** `Task <task-id> archived.` <br>

<br>**Err:** `ARCHIVE_REJECTED: Only Done or Cancelled tasks may be archived.` | `tasks/board.json`, `tasks/history.json`, `logs/` |
| `/ofc logs [level]` | View audit logs filtered by optional severity (`Critical`, `High`, `Medium`, `Low`). *(`Manager`)* | Active session; building exists. | Read `logs/` entries; filter by `[level]` if provided. | **OK:** Filtered log entries. <br>

<br>**Err:** `LOGS_UNAVAILABLE` | None (read-only) |

## 7. Pipeline Engine, Auto-Chain, Revisions & Dual-Gate QA

* **Flow:** `Manager` -> `Researcher` (when needed) -> `Specialist` (`Designer` / `Coder` / `Writer`) -> `Tester` -> `Reviewer` -> `Success`.
* **Pipeline States:** `Pending`, `Running`, `Waiting`, `Failed`, `Revision Required`, `Approved`, `Completed`, `Cancelled`.
* **`pipeline_auto_chain` Behavior:**
* When `true` (default): After a stage completes cleanly, automatically advance to the next eligible stage (`Researcher` if needed -> `Specialist` -> `Tester` -> `Reviewer` -> `Success` once both `tester_passed` and `reviewer_passed` are `true`), pausing only on `Revision Required`, `Failed`, `Waiting`, or `Cancelled`.
* When `false`: Each stage completes and enters `Waiting` until explicitly triggered by `Manager` or the user.


* **QA Field Separation & Reset Rules:**
* `tester_passed` (`boolean` in `tasks/pipeline.json`) represents **only** the `Tester` verdict.
* `reviewer_passed` (`boolean` in `tasks/pipeline.json`) represents **only** the `Reviewer` verdict.
* `test_status` (`"Not Run" | "Passed" | "Failed"` in `tasks/board.json`) represents **only** the technical `Tester` result (`"Not Run"` initially or after a reset/revision, `"Passed"` when `Tester` passes, `"Failed"` when `Tester` fails). A `Reviewer` failure must **not** alter `test_status`.
* Whenever **any** QA check fails or a new revision cycle starts, set `tester_passed = false`, `reviewer_passed = false`, and `test_status = "Not Run"`. Prior QA outcomes are invalid in a new revision; after `Editor` finishes revisions, **both `Tester` and `Reviewer` must run again** and both must pass before `Success`.
* `Tester` and `Reviewer` must never take over each other's responsibility.


* **Revision Limit (`max_revisions: 3` default):** Initial production is **0** revisions. Each failed QA cycle increments `revision_count` by **1** and routes to `Editor`. If the **3rd** revision fails QA, stop automatic looping, set state to `Failed`, log `REVISION_LIMIT_EXCEEDED`, and notify `Manager` and the user. Revision history is append-only and cannot be deleted.

## 8. JSON Schemas & Validation Rules (v2.0.0)

Every JSON file requires `"schema_version": "2.0.0"` and `"updated_at"` (ISO-8601 date-time string).

### 8.1 `tasks/inbox.json`

```json
{
  "$schema": "[https://json-schema.org/draft/2020-12/schema](https://json-schema.org/draft/2020-12/schema)",
  "type": "object",
  "required": ["schema_version", "messages", "updated_at"],
  "properties": {
    "schema_version": { "type": "string", "const": "2.0.0" },
    "messages": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["inbox_id", "sender", "command", "priority", "status", "created_at"],
        "properties": {
          "inbox_id": { "type": "string", "minLength": 1 },
          "sender": { "type": "string", "minLength": 1 },
          "command": { "type": "string", "minLength": 1 },
          "priority": { "type": "string", "enum": ["[Urgent]", "[Normal]", "[Low]"], "default": "[Normal]" },
          "status": { "type": "string", "enum": ["Queued", "Forwarded", "Processed", "Failed"], "default": "Queued" },
          "created_at": { "type": "string", "format": "date-time" }
        },
        "additionalProperties": false
      }
    },
    "updated_at": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}

```

### 8.2 `config/office.json`

```json
{
  "$schema": "[https://json-schema.org/draft/2020-12/schema](https://json-schema.org/draft/2020-12/schema)",
  "type": "object",
  "required": ["schema_version", "office_id", "name", "office_type", "building_path", "initialized", "updated_at"],
  "properties": {
    "schema_version": { "type": "string", "const": "2.0.0" },
    "office_id": { "type": "string", "minLength": 1 },
    "name": { "type": "string", "minLength": 1, "maxLength": 120 },
    "office_type": { "type": "string", "enum": ["Software Agency", "Content Studio", "General Project Team", "Custom"], "default": "General Project Team" },
    "building_path": { "type": "string", "minLength": 1 },
    "initialized": { "type": "boolean", "default": false },
    "description": { "type": "string" },
    "updated_at": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}

```

### 8.3 `config/settings.json`

```json
{
  "$schema": "[https://json-schema.org/draft/2020-12/schema](https://json-schema.org/draft/2020-12/schema)",
  "type": "object",
  "required": ["schema_version", "max_revisions", "pipeline_auto_chain", "default_priority", "zip_retention_count", "updated_at"],
  "properties": {
    "schema_version": { "type": "string", "const": "2.0.0" },
    "max_revisions": { "type": "integer", "minimum": 0, "maximum": 10, "default": 3 },
    "pipeline_auto_chain": { "type": "boolean", "default": true },
    "default_priority": { "type": "string", "enum": ["[Urgent]", "[Normal]", "[Low]"], "default": "[Normal]" },
    "zip_retention_count": { "type": "integer", "minimum": 1, "maximum": 100, "default": 10 },
    "html_preview_enabled": { "type": "boolean", "default": false },
    "css_output_mode": { "type": "string", "enum": ["separate", "inline"], "default": "separate" },
    "updated_at": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}

```

### 8.4 `config/permissions.json`

```json
{
  "$schema": "[https://json-schema.org/draft/2020-12/schema](https://json-schema.org/draft/2020-12/schema)",
  "type": "object",
  "required": ["schema_version", "role_permissions", "allowed_paths", "prevent_last_member_removal", "updated_at"],
  "properties": {
    "schema_version": { "type": "string", "const": "2.0.0" },
    "role_permissions": {
      "type": "object",
      "required": ["Manager", "ManagerSender", "Researcher", "Designer", "Coder", "Writer", "Tester", "Reviewer", "Editor", "Success"],
      "properties": {
        "Manager": {
          "type": "object",
          "required": ["read", "write", "edit", "delete", "execute", "approve", "deliver"],
          "properties": {
            "read": { "type": "boolean" },
            "write": { "type": "boolean" },
            "edit": { "type": "boolean" },
            "delete": { "type": "boolean" },
            "execute": { "type": "boolean" },
            "approve": { "type": "boolean" },
            "deliver": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "ManagerSender": {
          "type": "object",
          "required": ["read", "write", "edit", "delete", "execute", "approve", "deliver"],
          "properties": {
            "read": { "type": "boolean" },
            "write": { "type": "boolean" },
            "edit": { "type": "boolean" },
            "delete": { "type": "boolean" },
            "execute": { "type": "boolean" },
            "approve": { "type": "boolean" },
            "deliver": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "Researcher": {
          "type": "object",
          "required": ["read", "write", "edit", "delete", "execute", "approve", "deliver"],
          "properties": {
            "read": { "type": "boolean" },
            "write": { "type": "boolean" },
            "edit": { "type": "boolean" },
            "delete": { "type": "boolean" },
            "execute": { "type": "boolean" },
            "approve": { "type": "boolean" },
            "deliver": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "Designer": {
          "type": "object",
          "required": ["read", "write", "edit", "delete", "execute", "approve", "deliver"],
          "properties": {
            "read": { "type": "boolean" },
            "write": { "type": "boolean" },
            "edit": { "type": "boolean" },
            "delete": { "type": "boolean" },
            "execute": { "type": "boolean" },
            "approve": { "type": "boolean" },
            "deliver": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "Coder": {
          "type": "object",
          "required": ["read", "write", "edit", "delete", "execute", "approve", "deliver"],
          "properties": {
            "read": { "type": "boolean" },
            "write": { "type": "boolean" },
            "edit": { "type": "boolean" },
            "delete": { "type": "boolean" },
            "execute": { "type": "boolean" },
            "approve": { "type": "boolean" },
            "deliver": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "Writer": {
          "type": "object",
          "required": ["read", "write", "edit", "delete", "execute", "approve", "deliver"],
          "properties": {
            "read": { "type": "boolean" },
            "write": { "type": "boolean" },
            "edit": { "type": "boolean" },
            "delete": { "type": "boolean" },
            "execute": { "type": "boolean" },
            "approve": { "type": "boolean" },
            "deliver": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "Tester": {
          "type": "object",
          "required": ["read", "write", "edit", "delete", "execute", "approve", "deliver"],
          "properties": {
            "read": { "type": "boolean" },
            "write": { "type": "boolean" },
            "edit": { "type": "boolean" },
            "delete": { "type": "boolean" },
            "execute": { "type": "boolean" },
            "approve": { "type": "boolean" },
            "deliver": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "Reviewer": {
          "type": "object",
          "required": ["read", "write", "edit", "delete", "execute", "approve", "deliver"],
          "properties": {
            "read": { "type": "boolean" },
            "write": { "type": "boolean" },
            "edit": { "type": "boolean" },
            "delete": { "type": "boolean" },
            "execute": { "type": "boolean" },
            "approve": { "type": "boolean" },
            "deliver": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "Editor": {
          "type": "object",
          "required": ["read", "write", "edit", "delete", "execute", "approve", "deliver"],
          "properties": {
            "read": { "type": "boolean" },
            "write": { "type": "boolean" },
            "edit": { "type": "boolean" },
            "delete": { "type": "boolean" },
            "execute": { "type": "boolean" },
            "approve": { "type": "boolean" },
            "deliver": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "Success": {
          "type": "object",
          "required": ["read", "write", "edit", "delete", "execute", "approve", "deliver"],
          "properties": {
            "read": { "type": "boolean" },
            "write": { "type": "boolean" },
            "edit": { "type": "boolean" },
            "delete": { "type": "boolean" },
            "execute": { "type": "boolean" },
            "approve": { "type": "boolean" },
            "deliver": { "type": "boolean" }
          },
          "additionalProperties": false
        }
      },
      "additionalProperties": false
    },
    "allowed_paths": {
      "type": "object",
      "required": ["Manager", "ManagerSender", "Researcher", "Designer", "Coder", "Writer", "Tester", "Reviewer", "Editor", "Success"],
      "properties": {
        "Manager": { "type": "array", "items": { "type": "string", "minLength": 1 } },
        "ManagerSender": { "type": "array", "items": { "type": "string", "minLength": 1 } },
        "Researcher": { "type": "array", "items": { "type": "string", "minLength": 1 } },
        "Designer": { "type": "array", "items": { "type": "string", "minLength": 1 } },
        "Coder": { "type": "array", "items": { "type": "string", "minLength": 1 } },
        "Writer": { "type": "array", "items": { "type": "string", "minLength": 1 } },
        "Tester": { "type": "array", "items": { "type": "string", "minLength": 1 } },
        "Reviewer": { "type": "array", "items": { "type": "string", "minLength": 1 } },
        "Editor": { "type": "array", "items": { "type": "string", "minLength": 1 } },
        "Success": { "type": "array", "items": { "type": "string", "minLength": 1 } }
      },
      "additionalProperties": false
    },
    "prevent_last_member_removal": { "type": "boolean", "default": true },
    "updated_at": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}

```

### 8.5 `members/members.json`

```json
{
  "$schema": "[https://json-schema.org/draft/2020-12/schema](https://json-schema.org/draft/2020-12/schema)",
  "type": "object",
  "required": ["schema_version", "members", "updated_at"],
  "properties": {
    "schema_version": { "type": "string", "const": "2.0.0" },
    "members": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["username", "role", "active", "workload", "joined_at"],
        "properties": {
          "username": { "type": "string", "minLength": 1 },
          "role": { "type": "string", "enum": ["Manager", "ManagerSender", "Researcher", "Designer", "Coder", "Writer", "Tester", "Reviewer", "Editor", "Success"] },
          "active": { "type": "boolean", "default": true },
          "workload": { "type": "integer", "minimum": 0, "default": 0 },
          "joined_at": { "type": "string", "format": "date-time" }
        },
        "additionalProperties": false
      }
    },
    "updated_at": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}

```

### 8.6 `members/roles.json`

```json
{
  "$schema": "[https://json-schema.org/draft/2020-12/schema](https://json-schema.org/draft/2020-12/schema)",
  "type": "object",
  "required": ["schema_version", "roles", "updated_at"],
  "properties": {
    "schema_version": { "type": "string", "const": "2.0.0" },
    "roles": {
      "type": "object",
      "required": ["Manager", "ManagerSender", "Researcher", "Designer", "Coder", "Writer", "Tester", "Reviewer", "Editor", "Success"],
      "properties": {
        "Manager": {
          "type": "object",
          "required": ["responsibilities", "workspace", "preset_available"],
          "properties": {
            "responsibilities": { "type": "array", "items": { "type": "string", "minLength": 1 } },
            "workspace": { "type": "string", "minLength": 1 },
            "preset_available": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "ManagerSender": {
          "type": "object",
          "required": ["responsibilities", "workspace", "preset_available"],
          "properties": {
            "responsibilities": { "type": "array", "items": { "type": "string", "minLength": 1 } },
            "workspace": { "type": "string", "minLength": 1 },
            "preset_available": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "Researcher": {
          "type": "object",
          "required": ["responsibilities", "workspace", "preset_available"],
          "properties": {
            "responsibilities": { "type": "array", "items": { "type": "string", "minLength": 1 } },
            "workspace": { "type": "string", "minLength": 1 },
            "preset_available": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "Designer": {
          "type": "object",
          "required": ["responsibilities", "workspace", "preset_available"],
          "properties": {
            "responsibilities": { "type": "array", "items": { "type": "string", "minLength": 1 } },
            "workspace": { "type": "string", "minLength": 1 },
            "preset_available": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "Coder": {
          "type": "object",
          "required": ["responsibilities", "workspace", "preset_available"],
          "properties": {
            "responsibilities": { "type": "array", "items": { "type": "string", "minLength": 1 } },
            "workspace": { "type": "string", "minLength": 1 },
            "preset_available": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "Writer": {
          "type": "object",
          "required": ["responsibilities", "workspace", "preset_available"],
          "properties": {
            "responsibilities": { "type": "array", "items": { "type": "string", "minLength": 1 } },
            "workspace": { "type": "string", "minLength": 1 },
            "preset_available": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "Tester": {
          "type": "object",
          "required": ["responsibilities", "workspace", "preset_available"],
          "properties": {
            "responsibilities": { "type": "array", "items": { "type": "string", "minLength": 1 } },
            "workspace": { "type": "string", "minLength": 1 },
            "preset_available": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "Reviewer": {
          "type": "object",
          "required": ["responsibilities", "workspace", "preset_available"],
          "properties": {
            "responsibilities": { "type": "array", "items": { "type": "string", "minLength": 1 } },
            "workspace": { "type": "string", "minLength": 1 },
            "preset_available": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "Editor": {
          "type": "object",
          "required": ["responsibilities", "workspace", "preset_available"],
          "properties": {
            "responsibilities": { "type": "array", "items": { "type": "string", "minLength": 1 } },
            "workspace": { "type": "string", "minLength": 1 },
            "preset_available": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "Success": {
          "type": "object",
          "required": ["responsibilities", "workspace", "preset_available"],
          "properties": {
            "responsibilities": { "type": "array", "items": { "type": "string", "minLength": 1 } },
            "workspace": { "type": "string", "minLength": 1 },
            "preset_available": { "type": "boolean" }
          },
          "additionalProperties": false
        }
      },
      "additionalProperties": false
    },
    "updated_at": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}

```

### 8.7 `tasks/board.json`

```json
{
  "$schema": "[https://json-schema.org/draft/2020-12/schema](https://json-schema.org/draft/2020-12/schema)",
  "type": "object",
  "required": ["schema_version", "columns", "tasks", "updated_at"],
  "properties": {
    "schema_version": { "type": "string", "const": "2.0.0" },
    "columns": {
      "type": "object",
      "required": ["To Do", "In Progress", "Done"],
      "properties": {
        "To Do": { "type": "array", "items": { "type": "string" } },
        "In Progress": { "type": "array", "items": { "type": "string" } },
        "Done": { "type": "array", "items": { "type": "string" } }
      },
      "additionalProperties": false
    },
    "tasks": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["task_id", "title", "description", "assigned_member", "priority", "severity", "status", "pipeline_state", "created_at", "updated_at", "due_date", "dependencies", "deliverable_path", "revision_count", "test_status"],
        "properties": {
          "task_id": { "type": "string", "minLength": 1 },
          "title": { "type": "string", "minLength": 1 },
          "description": { "type": "string" },
          "assigned_member": { "type": ["string", "null"] },
          "priority": { "type": "string", "enum": ["[Urgent]", "[Normal]", "[Low]"] },
          "severity": { "type": "string", "enum": ["Critical", "High", "Medium", "Low"] },
          "status": { "type": "string", "enum": ["To Do", "In Progress", "Done", "Cancelled"] },
          "pipeline_state": { "type": "string", "enum": ["Pending", "Running", "Waiting", "Failed", "Revision Required", "Approved", "Completed", "Cancelled"] },
          "created_at": { "type": "string", "format": "date-time" },
          "updated_at": { "type": "string", "format": "date-time" },
          "due_date": { "type": ["string", "null"], "format": "date-time" },
          "dependencies": { "type": "array", "items": { "type": "string" } },
          "deliverable_path": { "type": ["string", "null"] },
          "revision_count": { "type": "integer", "minimum": 0, "default": 0 },
          "test_status": { "type": "string", "enum": ["Not Run", "Passed", "Failed"] }
        },
        "additionalProperties": false
      }
    },
    "updated_at": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}

```

* **`Cancelled` Tasks:** Never placed in `columns["Done"]` or displayed as completed; excluded from `columns["To Do"]` and `columns["In Progress"]`, logged in `tasks/history.json.events`, and moved into `tasks/history.json.archived_tasks` via `/ofc archive <task-id>`.

### 8.8 `tasks/history.json`

```json
{
  "$schema": "[https://json-schema.org/draft/2020-12/schema](https://json-schema.org/draft/2020-12/schema)",
  "type": "object",
  "required": ["schema_version", "events", "archived_tasks", "updated_at"],
  "properties": {
    "schema_version": { "type": "string", "const": "2.0.0" },
    "events": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["event_id", "task_id", "action", "from_status", "to_status", "actor", "timestamp", "notes"],
        "properties": {
          "event_id": { "type": "string", "minLength": 1 },
          "task_id": { "type": "string", "minLength": 1 },
          "action": { "type": "string", "minLength": 1 },
          "from_status": { "type": ["string", "null"] },
          "to_status": { "type": "string", "minLength": 1 },
          "actor": { "type": "string", "minLength": 1 },
          "timestamp": { "type": "string", "format": "date-time" },
          "notes": { "type": "string" }
        },
        "additionalProperties": false
      }
    },
    "archived_tasks": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["task_id", "title", "description", "assigned_member", "priority", "severity", "status", "pipeline_state", "created_at", "updated_at", "due_date", "dependencies", "deliverable_path", "revision_count", "test_status"],
        "properties": {
          "task_id": { "type": "string", "minLength": 1 },
          "title": { "type": "string", "minLength": 1 },
          "description": { "type": "string" },
          "assigned_member": { "type": ["string", "null"] },
          "priority": { "type": "string", "enum": ["[Urgent]", "[Normal]", "[Low]"] },
          "severity": { "type": "string", "enum": ["Critical", "High", "Medium", "Low"] },
          "status": { "type": "string", "enum": ["To Do", "In Progress", "Done", "Cancelled"] },
          "pipeline_state": { "type": "string", "enum": ["Pending", "Running", "Waiting", "Failed", "Revision Required", "Approved", "Completed", "Cancelled"] },
          "created_at": { "type": "string", "format": "date-time" },
          "updated_at": { "type": "string", "format": "date-time" },
          "due_date": { "type": ["string", "null"], "format": "date-time" },
          "dependencies": { "type": "array", "items": { "type": "string" } },
          "deliverable_path": { "type": ["string", "null"] },
          "revision_count": { "type": "integer", "minimum": 0, "default": 0 },
          "test_status": { "type": "string", "enum": ["Not Run", "Passed", "Failed"] }
        },
        "additionalProperties": false
      }
    },
    "updated_at": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}

```

### 8.9 `tasks/revisions.json`

```json
{
  "$schema": "[https://json-schema.org/draft/2020-12/schema](https://json-schema.org/draft/2020-12/schema)",
  "type": "object",
  "required": ["schema_version", "revisions", "updated_at"],
  "properties": {
    "schema_version": { "type": "string", "const": "2.0.0" },
    "revisions": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["revision_id", "task_id", "revision_number", "requested_by", "assigned_editor", "feedback", "outcome"],
        "properties": {
          "revision_id": { "type": "string", "minLength": 1 },
          "task_id": { "type": "string", "minLength": 1 },
          "revision_number": { "type": "integer", "minimum": 1 },
          "requested_by": { "type": "string", "minLength": 1 },
          "assigned_editor": { "type": "string", "minLength": 1 },
          "feedback": { "type": "string", "minLength": 1 },
          "outcome": { "type": "string", "enum": ["Pending", "Re-tested", "Approved", "Limit Reached"] }
        },
        "additionalProperties": false
      }
    },
    "updated_at": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}

```

### 8.10 `tasks/pipeline.json`

```json
{
  "$schema": "[https://json-schema.org/draft/2020-12/schema](https://json-schema.org/draft/2020-12/schema)",
  "type": "object",
  "required": ["schema_version", "runs", "updated_at"],
  "properties": {
    "schema_version": { "type": "string", "const": "2.0.0" },
    "runs": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["run_id", "task_id", "current_stage", "state", "tester_passed", "reviewer_passed", "last_error", "updated_at"],
        "properties": {
          "run_id": { "type": "string", "minLength": 1 },
          "task_id": { "type": "string", "minLength": 1 },
          "current_stage": { "type": "string", "minLength": 1 },
          "state": { "type": "string", "enum": ["Pending", "Running", "Waiting", "Failed", "Revision Required", "Approved", "Completed", "Cancelled"] },
          "tester_passed": { "type": "boolean" },
          "reviewer_passed": { "type": "boolean" },
          "last_error": { "type": ["string", "null"] },
          "updated_at": { "type": "string", "format": "date-time" }
        },
        "additionalProperties": false
      }
    },
    "updated_at": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}

```

## 9. Error Handling, Design Standards & ZIP Delivery

* **Error Records & Severity (`Critical`, `High`, `Medium`, `Low`):** Track `error_code`, `description`, `affected_target`, `severity`, `timestamp`, `recovery_method`, and `outcome`. Notify User and `Manager` on `Critical` or `High` errors. For corrupt JSON, back up before recovery, restore from a valid backup, and halt if recovery fails.
* **Audit Logs (`logs/`):** Append-only records of commands, activations/deactivations, file reads/writes, member/role edits, permission violations, task changes, pipeline stages, `Tester`/`Reviewer` verdicts, revisions, backups/restores, and ZIP results. Never edit past log entries.
* **HTML/CSS Design:** `Designer` creates UI/UX, HTML, separate `.css` files by default (`css_output_mode: "separate"`), responsive layouts, components, and custom tables (`design/`). Inline CSS is used only when requested; live HTML preview is not claimed if unsupported; all design outputs pass `Tester` and `Reviewer`.
* **ZIP Delivery:** Place approved outputs in `final/` (no temp/cache files), update `final/latest.zip`, create `archives/BdyeOffice_YYYY-MM-DD_HH-mm-ss.zip`, record a manifest, enforce `zip_retention_count`, and verify readability before reporting success. If filesystem or ZIP tools are unavailable, explicitly report that ZIP creation and verification were not performed.

```

```
