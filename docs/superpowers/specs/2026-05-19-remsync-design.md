# remsync — Design

**Status:** Draft
**Date:** 2026-05-19
**Target:** macOS 14+, Swift 6, SwiftUI
**Repo:** github.com/Andavin/familyhub (the synced peer)

## 1. Purpose

remsync is a native macOS app that keeps a designated set of Apple Reminders lists in sync with corresponding lists/stores in a [FamilyHub](https://github.com/Andavin/familyhub) instance. It runs as a menu-bar app on a Mac Mini, owns its sync state, and exposes a small UI for list mapping, initial reconciliation, and status.

FamilyHub is treated as the source of truth for conflicts. Sync is bidirectional for most operations; recurrence creation is FamilyHub-only after the initial Apple-side import.

## 2. Goals

- Bidirectional sync of tasks and grocery items between Apple Reminders and FamilyHub
- Clean handling of recurring FamilyHub tasks via a single "current occurrence" Apple reminder
- One-way ingestion of tags from Apple `#hashtag` titles into FamilyHub tag entities, with rename propagation back to Apple
- One-way ingestion of recurrence from Apple → FamilyHub at import time (best-effort RRULE translation)
- UI for mapping Apple lists to FamilyHub lists or stores, initial reconciliation, and viewing sync status
- Stateful operation that survives restarts and Mac sleep without divergence
- macOS-native: EventKit directly, TCC prompt against the app's bundle, launch-at-login via SMAppService

## 3. Non-goals

- Cross-platform support (macOS only by virtue of EventKit)
- Sub-task / parent-child reminder hierarchies (FamilyHub does not model them)
- Sync of Apple-only fields with no FamilyHub equivalent (URL, location, attachments) — preserved on Apple side, ignored on sync
- Apple assignee/user routing — FamilyHub's `assigneeId` is never touched by sync
- Multi-instance support — one remsync process per Mac, one FamilyHub instance
- Code signing / notarization / App Store distribution
- Pagination — FamilyHub does not paginate and family-scale data is small enough not to need it

## 4. High-level architecture

Single Swift app, runs as `LSUIElement` menu-bar app. Optional launch-at-login via `SMAppService.loginItem`.

```
┌────────────────────────────────────────────────────────┐
│  UI Layer (SwiftUI)                                    │
│   • Menu bar item (status, manual sync, settings)      │
│   • Settings window (token, base URL, sync interval)   │
│   • Mapping window (Apple list ↔ FH list/store)        │
│   • Reconciliation wizard (first-run, on-demand)       │
│   • Status pane (last sync, errors, partial warnings)  │
└──────────────────────┬─────────────────────────────────┘
                       │ ObservableObject state
┌──────────────────────┴─────────────────────────────────┐
│  SyncCoordinator                                       │
│   • Schedules periodic passes (default 30s)            │
│   • Subscribes to EKEventStoreChangedNotification      │
│     for near-real-time Apple-side change pickup        │
│   • For each enabled mapping → ListSyncStrategy        │
└──────────────────────┬─────────────────────────────────┘
                       │
┌──────────────────────┴─────────────────────────────────┐
│  ListSyncStrategy (protocol)                           │
│   • TaskListSyncStrategy                               │
│       per-item dispatch on task.rrule:                 │
│         NonRecurringTaskItemHandler                    │
│         RecurringTaskItemHandler                       │
│   • GroceryListSyncStrategy                            │
│       GroceryItemHandler                               │
└────┬──────────────────────────────────────┬────────────┘
     │                                      │
┌────┴───────────────────────┐  ┌───────────┴────────────┐
│  Translation (pure)        │  │  ConflictResolver       │
│   FieldMapper              │  │  per-field, FH-wins     │
│   PriorityMapper           │  │  driven by hash diffs   │
│   RecurrenceMapper         │  └─────────────────────────┘
│   TitleHashtagParser       │
└────────────────────────────┘
     │
┌────┴───────────────────────┐  ┌─────────────────────────┐
│  Adapters (protocols)      │  │  Persistence            │
│   RemindersClient          │  │   StateStore (SQLite)   │
│   FamilyHubClient          │  │   ConfigStore (YAML)    │
└────────────────────────────┘  └─────────────────────────┘
```

### 4.1 Layer responsibilities (SRP)

| Layer | Responsibility | Does NOT |
|---|---|---|
| UI | Render state, capture user input, invoke commands on the coordinator | Run sync logic, talk to APIs |
| SyncCoordinator | Schedule, lifecycle, error surfacing, mapping iteration | Translate fields, resolve conflicts, persist |
| ListSyncStrategy | Enumerate both sides, dispatch per-item handlers | Field-level translation, raw API calls |
| ItemHandler | Reconcile one (apple, familyhub, mapping) triple | Enumerate the world, schedule retries |
| Translation | Pure functions over data | I/O, persistence |
| ConflictResolver | Decide per-field winner given (oldA, oldFH, newA, newFH) | Translate values, persist |
| StateStore | CRUD over mapping/snapshot/tombstone tables | Interpret meaning of records |
| RemindersClient | Wrap EventKit; expose async, testable surface | Decide what to do |
| FamilyHubClient | Wrap REST API; auth header, retries, parsing | Decide what to do |

## 5. Data model

### 5.1 Persistent state (SQLite, `~/Library/Application Support/remsync/state.sqlite`)

```sql
-- One row per Apple calendar that's currently mapped
CREATE TABLE list_mapping (
    apple_calendar_id          TEXT PRIMARY KEY,    -- EKCalendar.calendarIdentifier
    apple_calendar_title       TEXT NOT NULL,       -- cached for UI display
    kind                       TEXT NOT NULL        -- 'task' | 'grocery'
                               CHECK (kind IN ('task','grocery')),
    familyhub_list_id          INTEGER,             -- non-null iff kind='task'
    familyhub_store_id         INTEGER,             -- nullable for 'Any Store' iff kind='grocery'
    enabled                    INTEGER NOT NULL DEFAULT 1,
    last_synced_at             TEXT,                -- ISO-8601
    CHECK (
        (kind = 'task'    AND familyhub_list_id  IS NOT NULL AND familyhub_store_id IS NULL)
     OR (kind = 'grocery' AND familyhub_list_id  IS NULL)
    )
);

-- One row per synced task
CREATE TABLE task_mapping (
    apple_reminder_id          TEXT PRIMARY KEY,    -- EKReminder.calendarItemIdentifier
    familyhub_task_id          INTEGER NOT NULL UNIQUE,
    apple_calendar_id          TEXT NOT NULL REFERENCES list_mapping(apple_calendar_id),
    -- Snapshot of last-synced normalized field values, hashed for cheap diff
    apple_snapshot_hash        TEXT NOT NULL,       -- hash of normalized Apple-side fields
    familyhub_snapshot_hash    TEXT NOT NULL,
    -- Per-field hashes for fine-grained change detection / conflict resolution
    title_hash                 TEXT,
    notes_hash                 TEXT,
    due_at_hash                TEXT,
    priority_hash              TEXT,
    completed_hash             TEXT,
    tags_hash                  TEXT,                -- nullable; null when task has no tags
    last_synced_at             TEXT NOT NULL,
    -- For RecurringTaskItemHandler tombstone window
    previous_apple_reminder_id TEXT
);

CREATE TABLE grocery_mapping (
    apple_reminder_id          TEXT PRIMARY KEY,
    familyhub_grocery_id       INTEGER NOT NULL UNIQUE,
    apple_calendar_id          TEXT NOT NULL REFERENCES list_mapping(apple_calendar_id),
    apple_snapshot_hash        TEXT NOT NULL,
    familyhub_snapshot_hash    TEXT NOT NULL,
    name_hash                  TEXT,
    purchased_hash             TEXT,
    -- Sticky purchased flag; once we see lastPurchasedAt, this stays 1 until
    -- both sides actively delete. Prevents 4-hour-undo-window churn.
    is_purchased_sticky        INTEGER NOT NULL DEFAULT 0,
    last_synced_at             TEXT NOT NULL
);

CREATE TABLE tag_mapping (
    familyhub_tag_id           INTEGER PRIMARY KEY,
    tag_name                   TEXT NOT NULL UNIQUE COLLATE NOCASE,
    origin                     TEXT NOT NULL        -- 'apple' | 'familyhub'
                               CHECK (origin IN ('apple','familyhub')),
    created_at                 TEXT NOT NULL
);

CREATE TABLE sync_state (
    key                        TEXT PRIMARY KEY,
    value                      TEXT NOT NULL
);
-- known keys: 'last_full_pass_at', 'last_error_at', 'last_error_message'
```

### 5.2 Configuration (`~/Library/Application Support/remsync/config.yaml`)

```yaml
familyhub:
  base_url: https://familyhub.example.lan
  bearer_token_keychain_id: remsync.familyhub.token  # token itself in Keychain
sync:
  interval_seconds: 30
  enable_eventkit_notifications: true
logging:
  level: info       # debug | info | warning | error
  file: ~/Library/Logs/remsync/remsync.log
```

The token is **never** written to YAML in plaintext. The YAML carries a Keychain identifier; the actual token lives in macOS Keychain (`kSecClassGenericPassword`).

### 5.3 In-memory models

Swift types mirror FamilyHub's OpenAPI schemas verbatim where possible (`FHTask`, `FHList`, `FHGroceryItem`, `FHStore`, `FHTag`, `FHRecentPurchase`) and EKReminder/EKCalendar from EventKit. No premature abstraction over them — translation is explicit in the translation layer.

## 6. Sync semantics

### 6.1 Trigger sources

1. **Periodic timer** — every `sync.interval_seconds` seconds, run a full pass
2. **EKEventStoreChangedNotification** — when EventKit fires this, run an Apple-side-only pass (skip FamilyHub poll) within ~1 second
3. **Manual** — menu bar "Sync now" or settings button

Only one pass runs at a time. Triggers fired during a pass enqueue at most one follow-up pass.

### 6.2 Pass structure

For each enabled mapping in `list_mapping`:

1. **Enumerate Apple side**: `EKEventStore.fetchReminders(matching:)` for that calendar, including completed
2. **Enumerate FamilyHub side**:
   - kind=task → `GET /api/tasks?listId=<id>&includeCompleted=true`
   - kind=grocery → `GET /api/grocery?storeId=<id>` (or `storeId=null` for "Any Store")
3. **For each unique item identity** (union of mapped rows + new items on either side):
   - Resolve the appropriate `ItemHandler`
   - Call `handler.reconcile(apple: EKReminder?, familyhub: FH*?, mapping: row?)`
4. **Update `list_mapping.last_synced_at`**

Identity resolution:
- An item is in scope if it appears on Apple, FamilyHub, or in the mapping table for this list
- Three-way state: `(appleExists, familyhubExists, mappingExists)` → 8 cases handled in the handler

### 6.3 Case matrix (NonRecurringTaskItemHandler)

| apple | FH | mapping | meaning | action |
|---|---|---|---|---|
| ✓ | ✗ | ✗ | new on Apple | Create on FH, record mapping |
| ✗ | ✓ | ✗ | new on FH | Create on Apple, record mapping |
| ✓ | ✓ | ✗ | both exist, no mapping | Skip — should have been resolved in reconciliation wizard. Surface as a UI conflict |
| ✓ | ✓ | ✓ | normal sync | Diff, conflict-resolve per field, push diffs both ways |
| ✓ | ✗ | ✓ | FH deleted | Delete on Apple, drop mapping |
| ✗ | ✓ | ✓ | Apple deleted | Delete on FH, drop mapping |
| ✗ | ✗ | ✓ | both deleted | Drop mapping |
| ✗ | ✗ | ✗ | n/a | — |

### 6.4 RecurringTaskItemHandler

A FamilyHub task with `rrule != nil` is **recurring** and maps to a single Apple reminder representing the current occurrence. Behaviors:

- **Initial sync (FH → Apple)**: create an Apple reminder with `dueDate = task.dueAt`, no EKRecurrenceRule
- **Field change**: title/notes/priority/dueAt edits propagate normally (per `ConflictResolver`)
- **Completion on FH**: `POST /api/tasks/{id}/complete` is the FamilyHub-side mechanic. After it returns the updated task with a new `dueAt`:
  1. Mark the current Apple reminder complete
  2. Set `task_mapping.previous_apple_reminder_id = current apple_reminder_id`
  3. Create a new Apple reminder for the new occurrence
  4. Update `task_mapping.apple_reminder_id` to the new ID
- **Completion on Apple**: when we observe the current Apple reminder becoming completed, call `POST /api/tasks/{id}/complete` and run the above mark-complete-then-create flow with the response
- **Skip semantics**: deletion of an Apple reminder that's mapped to a recurring task → `POST /api/tasks/{id}/skip`. The response is either a Task (use it as the new occurrence) or `{ deleted: true }` (clear the mapping, the series is exhausted)
- **Echo suppression**: when we just created a fresh Apple reminder as part of completion advancement, the next Apple-side enumeration will see both the old (completed) and new (open) reminders. `previous_apple_reminder_id` tells us to expect the old reminder in completed state and not treat its "completion" as a new event to push back to FH. Clear `previous_apple_reminder_id` at the end of the first pass that observes the expected post-completion state (old reminder still completed, new reminder still present and active).

The 8-case identity matrix in §6.3 still applies; the behaviors above add recurring-specific logic on top of the base reconcile flow.

### 6.5 GroceryItemHandler

GroceryItem fields supported in sync:
- `name` ↔ EKReminder.title
- `lastPurchasedAt` (set/null) ↔ EKReminder.isCompleted (true/false)
- `amount` — **defaults to 1**, not parsed from title; user adjusts in FamilyHub if needed. Stays at 1 unless changed in FamilyHub
- `storeId` — derived from the mapping, never edited per-item by sync

Fields **not synced** (Apple-only or absent):
- notes (no GroceryItem equivalent — UI shows a one-time warning if user tries to add notes to a grocery-mapped Apple reminder)
- dueDate (no equivalent)
- priority (no equivalent)
- tags (GroceryItem has no `tagIds`)
- recurrence (drop; treat as one-off)

**4-hour undo-window handling** (sticky purchase):
- When `lastPurchasedAt` is observed non-null, set `grocery_mapping.is_purchased_sticky = 1` and mark the Apple reminder complete
- A subsequent pass that no longer sees the FH item in `GET /api/grocery` does **not** treat it as a delete if `is_purchased_sticky = 1`. The item moved to `/api/grocery/recent`; the Apple reminder stays completed; the mapping row stays
- An item is treated as deleted only when **either**:
  - the user manually deletes the Apple reminder (Apple-side deletion always wins as an explicit signal), **or**
  - the FH item is absent **and** `is_purchased_sticky = 0` (i.e., it was never observed as purchased)
- `is_purchased_sticky` is cleared if the FH item reappears in `GET /api/grocery` with `lastPurchasedAt = null` (i.e., user undid the purchase within 4 hours, or the same name was re-added later)

The 8-case identity matrix in §6.3 still applies; the rules above modify the "FH-absent" cases to account for the undo window.

Apple-side completion → FH:
- PATCH the grocery item to set purchased: FamilyHub's API for marking purchased is `PATCH /api/grocery/{id}` with `{ purchased: true }` (per spec). Body shape verified against openapi at implementation time
- Apple-side uncomplete → PATCH `{ purchased: false }` if still within FH's undo window; if FH no longer has the item in `/api/grocery`, the operation is informational only (log + ignore)

### 6.6 Tags

Apple stores tags inline in titles as `#tagname`. FamilyHub stores `Tag` entities and tasks reference them via `tagIds` (an array replaced wholesale on PATCH).

**Wire format invariant**: tag names on the wire (both directions) carry no `#` prefix. Only Apple's title rendering shows `#`.

**Operations**:

| Op | Direction | Behavior |
|---|---|---|
| Create tag entity | Apple → FH only | First Apple title containing `#newtag` for any task: idempotent `POST /api/tags` with `scope=task`, record in `tag_mapping` with `origin='apple'` |
| Create tag entity | FH → Apple | **No-op.** FH tags created directly in FH don't push into Apple titles. Recorded in `tag_mapping` with `origin='familyhub'` only when first observed |
| Rename tag | FH → Apple only (in practice) | FH rename detected by comparing `GET /api/tags?scope=task` results against `tag_mapping.tag_name` — any tag whose name changed triggers a title rewrite: `#oldname` → `#newname` across every Apple title in mapped task lists. Apple has no "rename tag" operation — when a user "renames" on Apple they're really just editing per-title hashtags, which we see as detach-old + attach-new at the per-task level |
| Attach tag to task | Bidirectional | Apple: add `#tagname` to title. FH: include in `tagIds` PATCH |
| Detach tag from task | Bidirectional | Apple: remove `#tagname` from title. FH: omit from `tagIds` PATCH |
| Delete tag entity | Manual on each side | remsync never auto-deletes tag entities |

**Tag-only handler concerns** (extracted from the per-task handlers):
- `TitleHashtagParser.parse(title) -> (cleanTitle, [String])`: strip `#tags` from title using a regex of `(^|\s)#([A-Za-z0-9_-]+)\b`. Conservative ASCII-only — avoids false positives on accidental `#` usage in titles like "Buy #2 pencils." If we discover the family actually uses non-ASCII tags, broaden to Unicode word chars. Returns clean title + tag names
- `TitleHashtagParser.format(cleanTitle, [String]) -> String`: append `" " + tags.map{"#"+$0}.joined(separator:" ")` if tags non-empty
- When PATCHing FH from Apple side: read clean title, compute tag IDs (creating missing ones), send both `title` and `tagIds`
- When updating Apple title from FH side: format the (FH title, FH tags) tuple back into a single title string

### 6.7 Conflict resolution

Per-field, FamilyHub wins on contested fields.

For each item with both sides existent and a mapping row:
1. Compute current normalized hashes per field
2. Compare to last-synced hashes:
   - `appleChanged = currentAppleHash != snapshotAppleHash`
   - `familyhubChanged = currentFHHash != snapshotFHHash`
3. For each field:
   - `(false, false)` → no-op
   - `(false, true)` → FH value → Apple
   - `(true, false)` → Apple value → FH
   - `(true, true)` → FH value → Apple (FH wins). Log at info level
4. After applying, write new snapshot hashes

Completion is a special field: the *transition* (false→true or true→false) is the change, not the timestamp. If both sides transitioned to completed since last sync, treat as completed; if both to uncompleted, uncompleted. If one direction each, FH wins.

### 6.8 Recurrence import (Apple → FH)

`RecurrenceMapper.toRRule(rule: EKRecurrenceRule) -> RRuleResult` translates at import time only (Apple reminder being newly synced to FH). After import, the FH RRULE is canonical and Apple's recurrence is overwritten (single-occurrence reminder, no EKRecurrenceRule).

**Translation matrix:**

| EKRecurrenceFrequency | EK extras supported | RRULE produced |
|---|---|---|
| daily | interval | `FREQ=DAILY;INTERVAL=N` |
| weekly | interval, daysOfTheWeek | `FREQ=WEEKLY;INTERVAL=N;BYDAY=MO,WE,FR` |
| monthly | interval, daysOfTheMonth | `FREQ=MONTHLY;INTERVAL=N;BYMONTHDAY=15` |
| yearly | interval, monthsOfTheYear | `FREQ=YEARLY;INTERVAL=N;BYMONTH=3` |
| any | recurrenceEnd.endDate | `;UNTIL=YYYYMMDDTHHMMSSZ` |
| any | recurrenceEnd.occurrenceCount | `;COUNT=N` |

**Unsupported** (return `.unsupported(reason)`):
- `setPositions` (e.g., "last weekday of month") — EKRecurrenceRule supports it; we'd add support if a real reminder uses it
- Mixed `daysOfTheWeek` + `weeksOfTheMonth` patterns
- Multiple `recurrenceEnd` semantics

**Behavior on unsupported / partial**:
- `.unsupported(reason)` → create FH task with `rrule = null` (one-off); surface partial-import warning in UI status pane with the Apple reminder ID and reason
- `.partial(rrule, reason)` → use the partial RRULE; surface info-level warning in UI

`recurFromCompletion` is set `false` on Apple-imported tasks (Apple has no notion of completion-relative recurrence). User can toggle in FH afterward.

### 6.9 Priority mapping

```swift
enum PriorityMapper {
    // FamilyHub:  0=none, 1=low, 2=med, 3=high
    // EKReminder: 0=none, 9=low, 5=med, 1=high  (Apple's published table)
    static func toApple(_ fh: Int) -> Int {
        switch fh { case 0: return 0; case 1: return 9; case 2: return 5; case 3: return 1; default: return 0 }
    }
    static func fromApple(_ ek: Int) -> Int {
        switch ek { case 0: return 0; case 1...3: return 3; case 4...6: return 2; case 7...9: return 1; default: return 0 }
    }
}
```

`fromApple` uses ranges because EK technically accepts 0-9; only 1/5/9 are surfaced in UI.

### 6.10 Field mapping reference

| Apple (EKReminder) | FamilyHub Task | Notes |
|---|---|---|
| `title` (with hashtags stripped) | `title` | hashtag handling per §6.6 |
| `notes` | `notes` | 1:1 |
| `dueDateComponents` | `dueAt`, `dueHasTime` | `dueHasTime=true` iff Apple components include hour |
| `priority` | `priority` | §6.9 |
| `isCompleted`, `completionDate` | `completedAt` | uses transition semantics §6.7 |
| `calendarItemIdentifier` | (no equivalent) | the Apple-side stable ID |
| `url`, `location`, `recurrenceRules` (after import) | — | Apple-only, preserved Apple-side, ignored on sync |
| (no equivalent) | `assigneeId`, `sortOrder`, `listId`, `completedBy` | FH-only, preserved on FH side, untouched by sync |

| Apple (EKReminder in grocery list) | FamilyHub GroceryItem | Notes |
|---|---|---|
| `title` | `name` | no hashtag handling |
| `isCompleted` (with completionDate) | `lastPurchasedAt` set/null | sticky semantics §6.5 |
| — | `amount` | defaults to 1, FH-edited |
| — | `storeId` | from mapping |

## 7. Initial reconciliation

On first launch (or on user request) for any mapped Apple list that has prior content:

1. **Inventory**: pull current Apple reminders and current FH items in that list/store
2. **Display side-by-side** in a wizard. No fuzzy matching — explicit user action only
3. **User actions per row**:
   - "Link these two" → create mapping rows with current state as the snapshot
   - "Apple → FamilyHub only" → push Apple item to FH, create mapping
   - "FamilyHub → Apple only" → push FH item to Apple, create mapping
   - "Skip" → leave both as orphans (will appear in next reconciliation pass)
4. **Bulk action**: "All from Apple" / "All from FH" / "Skip all"
5. After confirmation, normal sync takes over

Subsequent reconciliation triggers:
- User-initiated from menu
- After remapping an Apple list to a new FH target

## 8. Error handling

| Failure | Behavior |
|---|---|
| FamilyHub 5xx / network | Exponential backoff: 30s → 1m → 5m → 30m (cap). Surface latest error in menu bar (icon turns yellow). All other mappings keep trying. |
| FamilyHub 401 | Pause sync entirely, surface "token invalid" in menu bar (icon turns red), prompt to update in Settings |
| FamilyHub 4xx (per-item) | Log + record on the affected mapping row, skip the item, continue sync for siblings. UI status pane lists per-item errors |
| TCC revoked (EKAuthorizationStatus = denied) | Pause sync, menu bar red, prompt with deep-link to System Settings → Privacy → Reminders |
| Disk full / SQLite write fail | Pause sync, menu bar red, prompt |
| Translation partial / unsupported (recurrence) | Continue, surface in UI status pane as a warning, item still synced with reduced fidelity |

All errors log to `~/Library/Logs/remsync/remsync.log` with daily rotation (7-day retention).

Menu bar icon states:
- ⚪ idle (default)
- 🔵 syncing
- 🟢 last pass succeeded
- 🟡 last pass had per-item errors or partial translations
- 🔴 sync paused (auth / TCC / fatal)

## 9. UI flows

### 9.1 First launch

1. Welcome screen → request Reminders permission via `EKEventStore.requestFullAccessToReminders()`
2. If denied → blocking screen with "Open System Settings" button
3. If granted → settings screen for FamilyHub URL + token (token field uses `SecureField`, stored to Keychain on save)
4. "Test connection" button → `GET /api/lists` with the token; on 200 proceed, on error explain
5. Mapping screen: shows all Apple reminder lists in left column, FH lists/stores in right column. User picks a mapping kind per Apple list (Task / Grocery / Skip) and a target. Unmapped on either side is fine
6. For each mapped list with existing content → reconciliation wizard (§7)
7. Settings screen for sync interval, launch-at-login toggle, log level
8. Start sync

### 9.2 Menu bar item

- Icon (state per §8)
- "Sync now" — triggers immediate pass
- "Last sync: 12s ago — 47 items, 0 errors" or similar status line
- Open Mapping window
- Open Settings window
- Open Status window (per-item warnings, error history)
- Quit

### 9.3 Mapping window

Single table: `Apple list | Kind picker | Target picker | Status | Actions`. Apple lists not yet in the mapping table appear here as "Skip" by default. Changing a mapping prompts to re-run reconciliation for that list (since the target changed).

### 9.4 Status window

Three panes:
- Per-mapping: last sync, item counts, error count
- Recent warnings: partial recurrence imports, dropped fields (e.g., notes on grocery)
- Recent errors: last N FamilyHub or EventKit errors with timestamps

## 10. Authentication

- Bearer token per FamilyHub openapi: `Authorization: Bearer fh_<43 base64url chars>`
- Token stored in Keychain (`kSecClassGenericPassword`, service=`remsync`, account=`familyhub.token`)
- Token entered via Settings UI; YAML carries only the Keychain identifier
- 401 → pause sync, prompt for new token. No automatic token refresh (FH doesn't define one)

## 11. Adapter contracts

### 11.1 RemindersClient (protocol)

```swift
protocol RemindersClient {
    func requestAccess() async throws -> EKAuthorizationStatus
    func calendars() async throws -> [EKCalendar]   // reminder-typed only
    func reminders(in calendar: EKCalendar, includeCompleted: Bool) async throws -> [EKReminder]
    func reminder(id: String) async throws -> EKReminder?
    func create(in calendar: EKCalendar, draft: ReminderDraft) async throws -> EKReminder
    func update(_ reminder: EKReminder, with draft: ReminderDraft) async throws
    func setCompleted(_ reminder: EKReminder, completed: Bool, date: Date?) async throws
    func delete(_ reminder: EKReminder) async throws
    var changeNotifications: AsyncStream<Void> { get }
}
```

`ReminderDraft` is a plain struct of fields, allowing tests to construct one without an `EKEventStore`.

### 11.2 FamilyHubClient (protocol)

```swift
protocol FamilyHubClient {
    var tasks:    FHTaskAPI    { get }
    var lists:    FHListAPI    { get }
    var grocery:  FHGroceryAPI { get }
    var stores:   FHStoreAPI   { get }
    var tags:     FHTagAPI     { get }
}

protocol FHTaskAPI {
    func list(listId: Int?, includeCompleted: Bool) async throws -> [FHTask]
    func create(_ draft: FHTaskDraft) async throws -> FHTask
    func update(id: Int, patch: FHTaskPatch) async throws -> FHTask
    func delete(id: Int) async throws
    func complete(id: Int, action: FHCompleteAction, completedById: Int?) async throws -> FHTask
    func skip(id: Int) async throws -> FHSkipResult
}
// similar shape for other APIs
```

Retries (with exponential backoff per §8) live inside the client implementation, not in the strategies. Strategies receive a single resolved success/failure per call. The client is configured once at construction with retry policy; per-call overrides are not needed for the MVP.

## 12. Concurrency model

- Sync runs on a single `Task` owned by the `SyncCoordinator`. Strategies run sequentially within a pass. Per-item handlers are sequential within a strategy. No concurrent writes to either Apple or FamilyHub from this app — keeps reasoning simple, family-scale data is small
- EventKit calls are wrapped to run on EventKit's required thread/queue via continuations
- UI observes coordinator state via `@MainActor` `@Published` properties on an `ObservableObject` view-model
- SQLite access goes through an actor (`StateStore` is an `actor`) — serialized but cheap

## 13. Testing strategy

### 13.1 Unit tests (no I/O)
- `TitleHashtagParser.parse / format` round-trips
- `RecurrenceMapper.toRRule` — table-driven, covers every translation matrix row + edge cases
- `PriorityMapper` — exhaustive
- `ConflictResolver` — table-driven across all (appleChanged, fhChanged) × field combos
- Snapshot-hash computation determinism

### 13.2 Integration tests with fake adapters
- `MockRemindersClient` and `MockFamilyHubClient` — in-memory backed
- `SyncCoordinator` driven through scripted scenarios:
  - Create on Apple → appears on FH
  - Create on FH → appears on Apple
  - Both edit different fields → both edits land
  - Both edit same field → FH wins
  - Recurring complete on FH → new Apple reminder appears, old marked complete
  - Recurring complete on Apple → same outcome
  - Skip on Apple (delete) of recurring task → FH advances or deletes series
  - Grocery purchase on Apple → FH lastPurchasedAt set; 4h passes (simulated) → mapping persists, no re-create
  - Tag creation from Apple → FH tag entity created, association set
  - Tag rename in FH → Apple titles rewritten

### 13.3 Live tests (manual, dev mac only)
- TCC permission grant flow
- EventKit ↔ real Reminders.app round-trips
- FamilyHub against a local instance with a real token

### 13.4 What we do NOT test
- macOS app launch flows (SMAppService, etc.) — verified manually
- Code signing / Gatekeeper — out of scope

## 14. Configuration of unsigned distribution

- App built locally with Xcode
- Unsigned binary; first launch requires the user to right-click → Open to bypass Gatekeeper
- Hardened Runtime not required for personal use
- `LSUIElement = YES` in Info.plist (menu-bar only)
- `NSRemindersFullAccessUsageDescription` set to explain the TCC prompt
- No App Sandbox (we need to write to `~/Library/Application Support/remsync/`)
- Launch-at-login via `SMAppService.loginItem(identifier: "...helper.bundle.id")` — requires a small helper target, or use the simpler `SMAppService.mainApp` registration

## 15. Logging

- Structured logs via `os.Logger` with subsystem=`com.andavin.remsync`, categories: `sync`, `eventkit`, `familyhub`, `ui`
- File mirror at `~/Library/Logs/remsync/remsync.log`, JSON-lines format, daily rotation, 7-day retention
- Default level `info`; user-toggleable to `debug` in Settings

## 16. Open questions / TBD at implementation time

1. **Grocery purchase API body shape**: openapi spec mentions toggling via PATCH but exact body (`purchased: bool` vs setting `lastPurchasedAt`) needs verification against the live spec at implementation time. Should be a 5-minute check.
2. **EKCalendar "Groceries" list type**: irrelevant to functionality (we route by mapping, not by Apple list type) but worth surfacing in the UI as a visual hint that "this Apple list is a Groceries-type list, did you mean to map it as kind=grocery?" — a nicety, not required
3. **FH user identity for `addedById` / `completedBy`**: should grocery items added from Apple have an `addedById`? Easiest: leave null. If user wants attribution, they can configure a "default sync user" in remsync settings, but the simplest design is null. Punting to first feedback after MVP.
4. **First-sync ordering for new-on-both-sides without mapping** (case row 3 of §6.3): for MVP we surface to the user. Could automate with a "trust X side on collision" preference later.

## 17. Out of scope (for this design)

- Calendar event sync (only Reminders)
- Multi-FamilyHub instance support
- Cross-account Apple Reminders (sync across multiple iCloud accounts on one Mac)
- Apple Reminders list creation from remsync (lists must pre-exist; remsync only maps them)
- FamilyHub list/store creation from remsync (same — pre-exist, mapped)
- Webhook receiver for FamilyHub-side push (FamilyHub does not currently emit; polling is sufficient at family scale)
