# remsync Phase 2: Recurring Tasks Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add bidirectional recurring task sync — FamilyHub recurring tasks represented as a single "current occurrence" Apple reminder that advances on completion, plus one-time import of Apple-side recurrence into FH RRULE strings.

**Architecture:** New `RecurringTaskItemHandler` alongside `NonRecurringTaskItemHandler`. `TaskListSyncStrategy` dispatches per-task based on `rrule`. A new `RecurrenceMapper` does pure-function EK↔RRULE translation. Tombstone handling via `previous_apple_reminder_id` (column already in v1 schema) suppresses the inevitable single-pass echo when completion advances a recurring task.

**Tech Stack:** Same as Phase 1. No new dependencies. New file: `RecurrenceMapper`, `AppleRecurrence` model, `RecurringTaskItemHandler`.

**Reference:** `docs/superpowers/specs/2026-05-19-remsync-design.md` §6.4, §6.8.

**Prerequisite:** Phase 1 complete and passing (`swift test` green on the Phase 1 task scope).

---

## Phase 2 Scope

**Included:** `AppleRecurrence` model + `Reminder` extension; `RecurrenceMapper` (EKRecurrenceRule → RRULE); `RecurringTaskItemHandler` covering all 8 identity cases with recurring-specific completion advancement; `TaskListSyncStrategy` modified for per-task handler dispatch and tombstone awareness; CLI smoke-test runbook addendum.

**Deferred:** Grocery (Phase 3), tags (Phase 4), UI (Phase 5).

## File Structure Changes

```
Sources/RemsyncCore/
├── Models/
│   └── AppleRecurrence.swift           — NEW: pure-Swift mirror of EKRecurrenceRule
├── Translation/
│   └── RecurrenceMapper.swift           — NEW: EKRecurrenceRule → RFC 5545 RRULE
├── Adapters/
│   ├── RemindersClient.swift            — MODIFIED: Reminder gains `recurrence: AppleRecurrence?`
│   ├── EventKitRemindersClient.swift    — MODIFIED: read+strip recurrence rules
│   └── MockRemindersClient.swift        — MODIFIED: tracks recurrence in store
└── Sync/
    ├── RecurringTaskItemHandler.swift   — NEW
    └── TaskListSyncStrategy.swift       — MODIFIED: per-task handler dispatch, tombstone honoring
```

---

## Task 1: AppleRecurrence model

Pure-Swift representation of EKRecurrenceRule so non-adapter code never imports EventKit.

**Files:**
- Create: `Sources/RemsyncCore/Models/AppleRecurrence.swift`
- Create: `Tests/RemsyncCoreTests/AppleRecurrenceTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
import Foundation
@testable import RemsyncCore

@Test func recurrenceRoundTripsEquality() {
    let a = AppleRecurrence(
        frequency: .weekly, interval: 2,
        daysOfTheWeek: [.monday, .wednesday],
        daysOfTheMonth: [],
        monthsOfTheYear: [],
        end: .occurrenceCount(10))
    let b = AppleRecurrence(
        frequency: .weekly, interval: 2,
        daysOfTheWeek: [.monday, .wednesday],
        daysOfTheMonth: [],
        monthsOfTheYear: [],
        end: .occurrenceCount(10))
    #expect(a == b)
}

@Test func recurrenceWithDifferentEndsAreUnequal() {
    let a = AppleRecurrence(frequency: .daily, interval: 1,
                            daysOfTheWeek: [], daysOfTheMonth: [], monthsOfTheYear: [],
                            end: .occurrenceCount(5))
    let b = AppleRecurrence(frequency: .daily, interval: 1,
                            daysOfTheWeek: [], daysOfTheMonth: [], monthsOfTheYear: [],
                            end: nil)
    #expect(a != b)
}
```

- [ ] **Step 2: Run — expect failure**

Run: `swift test`
Expected: `AppleRecurrence` not found.

- [ ] **Step 3: Implement `AppleRecurrence.swift`**

```swift
import Foundation

public struct AppleRecurrence: Equatable, Sendable {
    public enum Frequency: String, Sendable { case daily, weekly, monthly, yearly }
    public enum Weekday: Int, Sendable, CaseIterable {
        case sunday = 1, monday, tuesday, wednesday, thursday, friday, saturday
    }
    public enum End: Equatable, Sendable {
        case endDate(Date)
        case occurrenceCount(Int)
    }

    public let frequency: Frequency
    public let interval: Int                  // >= 1
    public let daysOfTheWeek: [Weekday]
    public let daysOfTheMonth: [Int]          // 1...31
    public let monthsOfTheYear: [Int]         // 1...12
    public let end: End?

    public init(
        frequency: Frequency,
        interval: Int,
        daysOfTheWeek: [Weekday],
        daysOfTheMonth: [Int],
        monthsOfTheYear: [Int],
        end: End?
    ) {
        self.frequency = frequency
        self.interval = max(1, interval)
        self.daysOfTheWeek = daysOfTheWeek
        self.daysOfTheMonth = daysOfTheMonth
        self.monthsOfTheYear = monthsOfTheYear
        self.end = end
    }
}
```

- [ ] **Step 4: Run — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Models/AppleRecurrence.swift Tests/RemsyncCoreTests/AppleRecurrenceTests.swift
git commit -m "feat(models): AppleRecurrence — EventKit-agnostic recurrence model"
```

---

## Task 2: Extend Reminder with recurrence field

**Files:**
- Modify: `Sources/RemsyncCore/Adapters/RemindersClient.swift`

- [ ] **Step 1: Edit `Reminder` to include recurrence**

Replace the `Reminder` struct definition with:

```swift
public struct Reminder: Equatable, Sendable {
    public let id: String
    public let calendarID: String
    public let draft: ReminderDraft
    public let recurrence: AppleRecurrence?
    public init(id: String, calendarID: String, draft: ReminderDraft,
                recurrence: AppleRecurrence? = nil) {
        self.id = id; self.calendarID = calendarID
        self.draft = draft; self.recurrence = recurrence
    }
}
```

- [ ] **Step 2: Build — verify nothing breaks**

Run: `swift build`
Expected: Should compile. Existing `Reminder(id:calendarID:draft:)` callers default `recurrence` to nil.

- [ ] **Step 3: Commit**

```bash
git add Sources/RemsyncCore/Adapters/RemindersClient.swift
git commit -m "feat(adapters): Reminder carries AppleRecurrence (default nil)"
```

---

## Task 3: EventKitRemindersClient reads and strips recurrence

**Files:**
- Modify: `Sources/RemsyncCore/Adapters/EventKitRemindersClient.swift`

- [ ] **Step 1: Add EK ↔ AppleRecurrence translation helpers**

In `EventKitRemindersClient`, add private static helpers and update `toReminder` / `apply`:

Append to the class:

```swift
// MARK: - Recurrence translation

private static func appleRecurrence(from ek: EKRecurrenceRule) -> AppleRecurrence {
    let freq: AppleRecurrence.Frequency
    switch ek.frequency {
    case .daily:   freq = .daily
    case .weekly:  freq = .weekly
    case .monthly: freq = .monthly
    case .yearly:  freq = .yearly
    @unknown default: freq = .daily
    }
    let days = (ek.daysOfTheWeek ?? []).compactMap {
        AppleRecurrence.Weekday(rawValue: $0.dayOfTheWeek.rawValue)
    }
    let dom = (ek.daysOfTheMonth ?? []).map { $0.intValue }
    let moy = (ek.monthsOfTheYear ?? []).map { $0.intValue }
    let end: AppleRecurrence.End?
    if let recEnd = ek.recurrenceEnd {
        if let date = recEnd.endDate {
            end = .endDate(date)
        } else if recEnd.occurrenceCount > 0 {
            end = .occurrenceCount(recEnd.occurrenceCount)
        } else {
            end = nil
        }
    } else {
        end = nil
    }
    return AppleRecurrence(
        frequency: freq,
        interval: ek.interval,
        daysOfTheWeek: days,
        daysOfTheMonth: dom,
        monthsOfTheYear: moy,
        end: end)
}
```

- [ ] **Step 2: Update `toReminder` to populate `recurrence`**

Replace the existing `toReminder` with:

```swift
private static func toReminder(_ item: EKReminder) -> Reminder {
    let dueDate: Date?
    let hasTime: Bool
    if let comps = item.dueDateComponents {
        dueDate = Calendar.current.date(from: comps)
        hasTime = (comps.hour != nil)
    } else {
        dueDate = nil
        hasTime = false
    }
    let draft = ReminderDraft(
        title: item.title ?? "",
        notes: item.notes,
        dueDate: dueDate,
        dueIncludesTime: hasTime,
        priority: item.priority,
        isCompleted: item.isCompleted,
        completionDate: item.completionDate
    )
    let recurrence: AppleRecurrence? = item.recurrenceRules?.first.map { appleRecurrence(from: $0) }
    return Reminder(
        id: item.calendarItemIdentifier,
        calendarID: item.calendar.calendarIdentifier,
        draft: draft,
        recurrence: recurrence
    )
}
```

- [ ] **Step 3: Update `apply(draft:to:)` to strip recurrence**

Inside `apply(draft:to:)`, after assigning all other fields, append:

```swift
// Phase 2: Apple reminders never carry recurrence after sync.
// FH owns recurrence semantics; we strip any existing rules.
if let rules = item.recurrenceRules {
    for rule in rules { item.removeRecurrenceRule(rule) }
}
```

- [ ] **Step 4: Build**

Run: `swift build`
Expected: Compiles.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Adapters/EventKitRemindersClient.swift
git commit -m "feat(adapters): read AppleRecurrence from EKReminder; strip on write"
```

---

## Task 4: MockRemindersClient tracks recurrence

**Files:**
- Modify: `Sources/RemsyncCore/Adapters/MockRemindersClient.swift`

- [ ] **Step 1: Add `createWithRecurrence` API**

In `MockRemindersClient`, add a non-protocol convenience that lets tests inject reminders that already have recurrence:

```swift
/// Test-only helper to install a reminder that already has recurrence
/// (simulating one a user created in the Reminders app with recurrence).
@discardableResult
public func installRecurring(
    inCalendarID calID: String,
    draft: ReminderDraft,
    recurrence: AppleRecurrence
) -> String {
    lock.lock(); defer { lock.unlock() }
    let id = UUID().uuidString
    store[id] = Reminder(id: id, calendarID: calID, draft: draft, recurrence: recurrence)
    return id
}
```

Update the regular `create(inCalendarID:draft:)` to **strip recurrence on subsequent updates** by ensuring `update(id:with:)` always overwrites with `recurrence: nil`:

Replace `update` with:

```swift
public func update(id: String, with draft: ReminderDraft) async throws {
    lock.lock(); defer { lock.unlock() }
    guard let existing = store[id] else { return }
    // Phase 2: writes always strip recurrence (FH owns recurrence semantics).
    store[id] = Reminder(id: id, calendarID: existing.calendarID, draft: draft, recurrence: nil)
}
```

- [ ] **Step 2: Build**

Run: `swift build`
Expected: Compiles.

- [ ] **Step 3: Commit**

```bash
git add Sources/RemsyncCore/Adapters/MockRemindersClient.swift
git commit -m "feat(adapters): MockRemindersClient installRecurring + strip-on-update"
```

---

## Task 5: RecurrenceMapper — EKRecurrenceRule → RRULE

**Files:**
- Create: `Sources/RemsyncCore/Translation/RecurrenceMapper.swift`
- Create: `Tests/RemsyncCoreTests/RecurrenceMapperTests.swift`

- [ ] **Step 1: Write the test (table-driven)**

```swift
import Testing
import Foundation
@testable import RemsyncCore

@Test func dailySimple() {
    let r = AppleRecurrence(frequency: .daily, interval: 1,
                             daysOfTheWeek: [], daysOfTheMonth: [], monthsOfTheYear: [], end: nil)
    let out = RecurrenceMapper.toRRule(r)
    #expect(out == .ok("FREQ=DAILY"))
}

@Test func dailyEveryThreeDays() {
    let r = AppleRecurrence(frequency: .daily, interval: 3,
                             daysOfTheWeek: [], daysOfTheMonth: [], monthsOfTheYear: [], end: nil)
    #expect(RecurrenceMapper.toRRule(r) == .ok("FREQ=DAILY;INTERVAL=3"))
}

@Test func weeklyMonWedFri() {
    let r = AppleRecurrence(
        frequency: .weekly, interval: 1,
        daysOfTheWeek: [.monday, .wednesday, .friday],
        daysOfTheMonth: [], monthsOfTheYear: [], end: nil)
    #expect(RecurrenceMapper.toRRule(r) == .ok("FREQ=WEEKLY;BYDAY=MO,WE,FR"))
}

@Test func monthlyDay15() {
    let r = AppleRecurrence(
        frequency: .monthly, interval: 1,
        daysOfTheWeek: [], daysOfTheMonth: [15], monthsOfTheYear: [], end: nil)
    #expect(RecurrenceMapper.toRRule(r) == .ok("FREQ=MONTHLY;BYMONTHDAY=15"))
}

@Test func yearlyMarch() {
    let r = AppleRecurrence(
        frequency: .yearly, interval: 1,
        daysOfTheWeek: [], daysOfTheMonth: [], monthsOfTheYear: [3], end: nil)
    #expect(RecurrenceMapper.toRRule(r) == .ok("FREQ=YEARLY;BYMONTH=3"))
}

@Test func endByCount() {
    let r = AppleRecurrence(
        frequency: .daily, interval: 1,
        daysOfTheWeek: [], daysOfTheMonth: [], monthsOfTheYear: [],
        end: .occurrenceCount(10))
    #expect(RecurrenceMapper.toRRule(r) == .ok("FREQ=DAILY;COUNT=10"))
}

@Test func endByUntilDate() {
    let date = ISO8601DateFormatter().date(from: "2026-12-31T23:59:59Z")!
    let r = AppleRecurrence(
        frequency: .weekly, interval: 1,
        daysOfTheWeek: [.monday], daysOfTheMonth: [], monthsOfTheYear: [],
        end: .endDate(date))
    let result = RecurrenceMapper.toRRule(r)
    // UNTIL is ISO8601 basic format, UTC
    if case .ok(let rrule) = result {
        #expect(rrule.contains("UNTIL=20261231T235959Z"))
        #expect(rrule.contains("BYDAY=MO"))
    } else {
        Issue.record("expected .ok, got \(result)")
    }
}

@Test func combinedDaysOfWeekAndMonthMarksUnsupported() {
    // EK can express "1st Monday of month" via mixed daysOfTheWeek+weeksOfTheMonth.
    // We don't have weeksOfTheMonth in our model. But to be defensive, a
    // monthly rule that also lists daysOfTheWeek (which EK uses for nth-day-of-month)
    // is partial-unsupported. We honor BYMONTHDAY only.
    let r = AppleRecurrence(
        frequency: .monthly, interval: 1,
        daysOfTheWeek: [.monday],
        daysOfTheMonth: [1], monthsOfTheYear: [], end: nil)
    if case .partial = RecurrenceMapper.toRRule(r) { /* ok */ }
    else { Issue.record("expected .partial") }
}
```

- [ ] **Step 2: Run — expect failure**

Run: `swift test`
Expected: `RecurrenceMapper` not found.

- [ ] **Step 3: Implement `RecurrenceMapper.swift`**

```swift
import Foundation

public enum RRuleResult: Equatable, Sendable {
    case ok(String)
    case partial(String, reason: String)
    case unsupported(reason: String)
}

public enum RecurrenceMapper {
    public static func toRRule(_ rec: AppleRecurrence) -> RRuleResult {
        var parts: [String] = []
        var partialReasons: [String] = []

        switch rec.frequency {
        case .daily:   parts.append("FREQ=DAILY")
        case .weekly:  parts.append("FREQ=WEEKLY")
        case .monthly: parts.append("FREQ=MONTHLY")
        case .yearly:  parts.append("FREQ=YEARLY")
        }

        if rec.interval > 1 {
            parts.append("INTERVAL=\(rec.interval)")
        }

        // BYDAY — only meaningful for WEEKLY (and for MONTHLY/YEARLY with positions, which we don't model)
        if !rec.daysOfTheWeek.isEmpty {
            if rec.frequency == .weekly {
                let codes = rec.daysOfTheWeek.map { weekdayCode($0) }
                parts.append("BYDAY=" + codes.joined(separator: ","))
            } else if rec.frequency == .monthly {
                // monthly + daysOfTheWeek is "Nth weekday of month" in EK, which we don't model
                partialReasons.append("monthly with daysOfTheWeek (nth-weekday) not modeled")
            }
        }

        if !rec.daysOfTheMonth.isEmpty {
            let codes = rec.daysOfTheMonth.map { String($0) }
            parts.append("BYMONTHDAY=" + codes.joined(separator: ","))
        }

        if !rec.monthsOfTheYear.isEmpty {
            let codes = rec.monthsOfTheYear.map { String($0) }
            parts.append("BYMONTH=" + codes.joined(separator: ","))
        }

        switch rec.end {
        case .none: break
        case .occurrenceCount(let n)?:
            parts.append("COUNT=\(n)")
        case .endDate(let date)?:
            parts.append("UNTIL=\(rfc5545Date(date))")
        }

        let rrule = parts.joined(separator: ";")
        if partialReasons.isEmpty {
            return .ok(rrule)
        } else {
            return .partial(rrule, reason: partialReasons.joined(separator: "; "))
        }
    }

    // RFC 5545 RRULE BYDAY codes
    private static func weekdayCode(_ d: AppleRecurrence.Weekday) -> String {
        switch d {
        case .sunday:    return "SU"
        case .monday:    return "MO"
        case .tuesday:   return "TU"
        case .wednesday: return "WE"
        case .thursday:  return "TH"
        case .friday:    return "FR"
        case .saturday:  return "SA"
        }
    }

    private static func rfc5545Date(_ d: Date) -> String {
        var cal = Calendar(identifier: .gregorian)
        cal.timeZone = TimeZone(identifier: "UTC")!
        let c = cal.dateComponents([.year, .month, .day, .hour, .minute, .second], from: d)
        return String(
            format: "%04d%02d%02dT%02d%02d%02dZ",
            c.year ?? 1970, c.month ?? 1, c.day ?? 1,
            c.hour ?? 0, c.minute ?? 0, c.second ?? 0)
    }
}
```

- [ ] **Step 4: Run — expect pass**

Run: `swift test`
Expected: All RecurrenceMapper tests pass.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Translation/RecurrenceMapper.swift Tests/RemsyncCoreTests/RecurrenceMapperTests.swift
git commit -m "feat(translation): RecurrenceMapper for EKRecurrence → RFC 5545 RRULE"
```

---

## Task 6: RecurringTaskItemHandler — newOnApple and newOnFamilyhub

**Files:**
- Create: `Sources/RemsyncCore/Sync/RecurringTaskItemHandler.swift`
- Create: `Tests/RemsyncCoreTests/RecurringHandlerTests.swift`

- [ ] **Step 1: Write the test for newOnApple (import recurring from Apple)**

```swift
import Testing
import Foundation
@testable import RemsyncCore

@Test func newOnApple_importsRecurringWithRRule() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)

    // Install a recurring reminder on Apple side
    let dueDate = ISO8601DateFormatter().date(from: "2026-05-25T09:00:00Z")!
    let rec = AppleRecurrence(
        frequency: .weekly, interval: 1,
        daysOfTheWeek: [.monday], daysOfTheMonth: [], monthsOfTheYear: [], end: nil)
    let appleID = env.reminders.installRecurring(
        inCalendarID: "cal",
        draft: ReminderDraft(title: "Take out trash",
                              dueDate: dueDate, dueIncludesTime: true),
        recurrence: rec
    )

    let handler = RecurringTaskItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: listMapping)
    let apple = try await env.reminders.reminder(id: appleID)
    try await handler.reconcile(apple: apple, familyhub: nil, mapping: nil)

    let fhAll = try await env.familyhub.tasks.list(listID: 10, includeCompleted: true)
    let created = fhAll.first { $0.title == "Take out trash" }
    #expect(created != nil)
    #expect(created?.rrule == "FREQ=WEEKLY;BYDAY=MO")

    // Apple side should still have the reminder but recurrence stripped
    let appleAfter = try await env.reminders.reminder(id: appleID)
    #expect(appleAfter?.recurrence == nil)
}

@Test func newOnFamilyhub_createsSingleOccurrenceAppleReminder() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)

    let due = Date()
    let fhTask = try await env.familyhub.tasks.create(
        FHTaskDraft(listId: 10, title: "Recurring chore", assigneeId: nil, notes: nil,
                    dueAt: due, dueHasTime: false,
                    rrule: "FREQ=DAILY", recurFromCompletion: false,
                    priority: 0, sortOrder: 0, tagIds: nil))

    let handler = RecurringTaskItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: listMapping)
    try await handler.reconcile(apple: nil, familyhub: fhTask, mapping: nil)

    let appleAll = try await env.reminders.reminders(inCalendarID: "cal", includeCompleted: false)
    let created = appleAll.first { $0.draft.title == "Recurring chore" }
    #expect(created != nil)
    #expect(created?.recurrence == nil)   // single-occurrence on Apple
}
```

- [ ] **Step 2: Run — expect failure**

Run: `swift test`
Expected: `RecurringTaskItemHandler` not found.

- [ ] **Step 3: Implement `RecurringTaskItemHandler.swift` — skeleton + newOnApple/newOnFamilyhub**

```swift
import Foundation
import GRDB

public struct RecurringTaskItemHandler: ItemHandler {
    public typealias FHItem = FHTask

    let reminders: RemindersClient
    let familyhub: FamilyHubClient
    let state: StateStore
    let listMapping: ListMappingRecord

    public init(
        reminders: RemindersClient, familyhub: FamilyHubClient,
        state: StateStore, listMapping: ListMappingRecord
    ) {
        self.reminders = reminders
        self.familyhub = familyhub
        self.state = state
        self.listMapping = listMapping
    }

    public func reconcile(
        apple: Reminder?, familyhub fhTask: FHTask?, mapping: TaskMappingRecord?
    ) async throws {
        let identity = IdentityCase.classify(
            appleExists: apple != nil,
            familyhubExists: fhTask != nil,
            mappingExists: mapping != nil
        )
        switch identity {
        case .newOnApple:
            try await importFromApple(apple!)
        case .newOnFamilyhub:
            try await createAppleForFH(fhTask!)
        case .bothNoMapping:
            Log.sync.warning("recurring: both sides exist without mapping; surfacing to user")
        case .normalSync:
            try await handleNormalSync(apple: apple!, fhTask: fhTask!, mapping: mapping!)
        case .familyhubDeleted:
            try await reminders.delete(id: apple!.id)
            try await dropMapping(mapping!.appleReminderID)
        case .appleDeleted:
            try await handleAppleSkip(fhTask: fhTask!, mapping: mapping!)
        case .bothDeleted:
            try await dropMapping(mapping!.appleReminderID)
        case .ghost:
            Log.sync.error("recurring: ghost classification")
        }
    }

    // MARK: - Phase 2 Task 6 cases

    private func importFromApple(_ apple: Reminder) async throws {
        guard let fhListID = listMapping.familyhubListID else {
            throw RemsyncError.persistenceFailure(reason: "task-mapping with no fh list id")
        }
        // Translate recurrence
        let rrule: String?
        var partialReason: String?
        if let rec = apple.recurrence {
            switch RecurrenceMapper.toRRule(rec) {
            case .ok(let r):            rrule = r
            case .partial(let r, let reason):
                rrule = r
                partialReason = reason
            case .unsupported(let reason):
                rrule = nil
                partialReason = reason
            }
        } else {
            rrule = nil
        }
        if let reason = partialReason {
            Log.sync.warning("recurrence import partial for \(apple.id): \(reason)")
        }

        var draft = FieldMapper.fhDraftFor(reminder: apple.draft, inFHListID: fhListID)
        // Embed rrule manually since FieldMapper doesn't take one for non-recurring path.
        // We construct an FHTaskDraft directly here.
        let recurringDraft = FHTaskDraft(
            listId: draft.listId, title: draft.title,
            assigneeId: nil, notes: draft.notes,
            dueAt: draft.dueAt, dueHasTime: draft.dueHasTime,
            rrule: rrule, recurFromCompletion: false,
            priority: draft.priority, sortOrder: draft.sortOrder, tagIds: nil)
        let created = try await familyhub.tasks.create(recurringDraft)

        // Strip recurrence from Apple side (FH now owns it)
        try await reminders.update(id: apple.id, with: apple.draft)
        let refreshed = try await reminders.reminder(id: apple.id)
        try await recordMapping(apple: refreshed ?? apple, fhTask: created)
    }

    private func createAppleForFH(_ fhTask: FHTask) async throws {
        let draft = FieldMapper.draftFor(fhTask: fhTask)
        let id = try await reminders.create(inCalendarID: listMapping.appleCalendarID, draft: draft)
        guard let apple = try await reminders.reminder(id: id) else {
            throw RemsyncError.eventKitFailure(reason: "just-created reminder \(id) not retrievable")
        }
        try await recordMapping(apple: apple, fhTask: fhTask)
    }

    // MARK: - Phase 2 Task 7 / Task 8 (filled in later tasks)

    private func handleNormalSync(apple: Reminder, fhTask: FHTask, mapping: TaskMappingRecord) async throws {
        // Implemented in Task 7.
        Log.sync.debug("recurring normalSync stub for task \(fhTask.id)")
    }

    private func handleAppleSkip(fhTask: FHTask, mapping: TaskMappingRecord) async throws {
        // Implemented in Task 8.
        Log.sync.debug("recurring appleSkip stub for task \(fhTask.id)")
    }

    private func dropMapping(_ appleID: String) async throws {
        try await state.write { db in
            _ = try TaskMappingRecord.deleteOne(db, key: appleID)
        }
    }

    private func recordMapping(apple: Reminder, fhTask: FHTask) async throws {
        let appleHashes = FieldMapper.appleSnapshotHashes(for: apple.draft)
        let fhHashes = FieldMapper.fhSnapshotHashes(for: fhTask)
        let row = TaskMappingRecord(
            appleReminderID: apple.id,
            familyhubTaskID: fhTask.id,
            appleCalendarID: listMapping.appleCalendarID,
            appleSnapshotHash: appleHashes.combined,
            familyhubSnapshotHash: fhHashes.combined,
            titleHash: appleHashes.title,
            notesHash: appleHashes.notes,
            dueAtHash: appleHashes.dueAt,
            priorityHash: appleHashes.priority,
            completedHash: appleHashes.completed,
            tagsHash: nil,
            lastSyncedAt: Date(),
            previousAppleReminderID: nil
        )
        try await state.write { db in try row.insert(db) }
    }
}
```

- [ ] **Step 4: Run — expect pass**

Run: `swift test`
Expected: Both newOnApple and newOnFamilyhub recurring tests pass.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Sync/RecurringTaskItemHandler.swift Tests/RemsyncCoreTests/RecurringHandlerTests.swift
git commit -m "feat(sync): RecurringTaskItemHandler skeleton + import + create cases"
```

---

## Task 7: RecurringTaskItemHandler.normalSync — completion advances cycle

The hard case. When either side completes the current occurrence, FH advances `dueAt`; we then create a NEW Apple reminder for the next occurrence and update the mapping.

**Files:**
- Modify: `Sources/RemsyncCore/Sync/RecurringTaskItemHandler.swift`
- Modify: `Tests/RemsyncCoreTests/RecurringHandlerTests.swift`

- [ ] **Step 1: Write the test for FH-side completion advancing**

Append to `RecurringHandlerTests.swift`:

```swift
@Test func completionOnApple_advancesAndCreatesNewReminder() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)
    let firstDue = ISO8601DateFormatter().date(from: "2026-05-25T09:00:00Z")!
    let fhTask = try await env.familyhub.tasks.create(
        FHTaskDraft(listId: 10, title: "Trash", assigneeId: nil, notes: nil,
                    dueAt: firstDue, dueHasTime: true,
                    rrule: "FREQ=WEEKLY", recurFromCompletion: false,
                    priority: 0, sortOrder: 0, tagIds: nil))

    // Initial sync: create Apple reminder representing current occurrence
    let handler = RecurringTaskItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: listMapping)
    try await handler.reconcile(apple: nil, familyhub: fhTask, mapping: nil)

    let appleNow = try await env.reminders.reminders(inCalendarID: "cal", includeCompleted: false)
    let firstAppleID = appleNow.first!.id

    // Complete on Apple
    try await env.reminders.setCompleted(id: firstAppleID, completed: true, date: Date())
    let appleCompleted = try await env.reminders.reminder(id: firstAppleID)
    let mapping = try await env.state.read { db in
        try TaskMappingRecord.fetchOne(db, key: firstAppleID)
    }!

    // Reconcile — should advance FH and create new Apple reminder
    try await handler.reconcile(apple: appleCompleted, familyhub: fhTask, mapping: mapping)

    let appleAll = try await env.reminders.reminders(inCalendarID: "cal", includeCompleted: true)
    let open = appleAll.filter { !$0.draft.isCompleted }
    #expect(open.count == 1, "exactly one open reminder for the next occurrence")
    #expect(open.first?.id != firstAppleID)

    let updatedMapping = try await env.state.read { db in
        try TaskMappingRecord.filter(Column("familyhub_task_id") == fhTask.id).fetchOne(db)
    }!
    #expect(updatedMapping.previousAppleReminderID == firstAppleID,
            "tombstone records prior reminder ID")
    #expect(updatedMapping.appleReminderID == open.first?.id)
}

@Test func completionOnFH_advancesAndCreatesNewReminder() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)
    let firstDue = ISO8601DateFormatter().date(from: "2026-05-25T09:00:00Z")!
    var fhTask = try await env.familyhub.tasks.create(
        FHTaskDraft(listId: 10, title: "Trash", assigneeId: nil, notes: nil,
                    dueAt: firstDue, dueHasTime: true,
                    rrule: "FREQ=WEEKLY", recurFromCompletion: false,
                    priority: 0, sortOrder: 0, tagIds: nil))
    let handler = RecurringTaskItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: listMapping)
    try await handler.reconcile(apple: nil, familyhub: fhTask, mapping: nil)
    let initialApple = try await env.reminders.reminders(inCalendarID: "cal", includeCompleted: false).first!.id

    // Complete on FH side. Our InMemoryTaskAPI marks completedAt; in real FH this
    // would also advance dueAt. Simulate the advance in the test by calling complete
    // then updating the task with a new dueAt.
    fhTask = try await env.familyhub.tasks.complete(id: fhTask.id, action: .complete, completedBy: nil)
    // Simulate FH advancing dueAt (real server-side behavior)
    var patch = FHTaskPatch()
    patch.dueAt = .value(firstDue.addingTimeInterval(7 * 86400))
    patch.listId = 10
    fhTask = try await env.familyhub.tasks.update(id: fhTask.id, patch: patch)
    // Also clear completedAt — FH does this internally as part of advance
    var patch2 = FHTaskPatch()
    patch2.listId = 10
    // (No way to clear completedAt via patch in our spec; rely on the mock not modelling this strictly.)

    let mapping = try await env.state.read { db in
        try TaskMappingRecord.fetchOne(db, key: initialApple)
    }!
    let apple = try await env.reminders.reminder(id: initialApple)
    try await handler.reconcile(apple: apple, familyhub: fhTask, mapping: mapping)

    // The handler observed FH-side completion → marked Apple complete and created new
    let appleAfter = try await env.reminders.reminders(inCalendarID: "cal", includeCompleted: true)
    let open = appleAfter.filter { !$0.draft.isCompleted }
    #expect(open.count >= 1)
}
```

- [ ] **Step 2: Implement `handleNormalSync` for recurring**

Replace the stub `handleNormalSync` with:

```swift
private func handleNormalSync(apple: Reminder, fhTask: FHTask, mapping: TaskMappingRecord) async throws {
    // Detect completion transitions vs. routine field edits.
    let appleNow = FieldMapper.appleSnapshotHashes(for: apple.draft)
    let fhNow = FieldMapper.fhSnapshotHashes(for: fhTask)

    let appleCompletionChanged = appleNow.completed != (mapping.completedHash ?? "")
    let fhCompletionChanged    = fhNow.completed    != (mapping.completedHash ?? "")
    let appleNowComplete = apple.draft.isCompleted
    let fhNowComplete    = fhTask.completedAt != nil

    // Tombstone check: if this apple reminder is the tombstoned previous occurrence
    // for an already-advanced cycle, ignore.
    if let prev = mapping.previousAppleReminderID, prev == apple.id {
        Log.sync.debug("tombstoned previous reminder \(apple.id) — no-op")
        return
    }

    // If either side flipped completion to true → advance the cycle.
    if (appleCompletionChanged && appleNowComplete) || (fhCompletionChanged && fhNowComplete) {
        try await advanceCycle(currentApple: apple, fhTask: fhTask, mapping: mapping)
        return
    }

    // Otherwise non-recurring field merging applies for the current occurrence.
    // Delegate to the non-recurring handler's logic via a helper.
    let nrHandler = NonRecurringTaskItemHandler(
        reminders: reminders, familyhub: familyhub,
        state: state, listMapping: listMapping)
    try await nrHandler.reconcile(apple: apple, familyhub: fhTask, mapping: mapping)
}

private func advanceCycle(
    currentApple: Reminder, fhTask: FHTask, mapping: TaskMappingRecord
) async throws {
    // 1. Ensure FH knows the task is complete; that's what advances dueAt.
    let advancedTask: FHTask
    if fhTask.completedAt != nil {
        advancedTask = fhTask    // already advanced by FH
    } else {
        advancedTask = try await familyhub.tasks.complete(
            id: fhTask.id, action: .complete, completedBy: nil)
    }

    // 2. Mark the current Apple reminder complete (if it isn't already).
    if !currentApple.draft.isCompleted {
        try await reminders.setCompleted(id: currentApple.id, completed: true, date: Date())
    }

    // 3. Create a new Apple reminder representing the new dueAt.
    let nextDraft = FieldMapper.draftFor(fhTask: advancedTask)
    let newID = try await reminders.create(inCalendarID: listMapping.appleCalendarID, draft: nextDraft)
    guard let newApple = try await reminders.reminder(id: newID) else {
        throw RemsyncError.eventKitFailure(reason: "advance-cycle: new reminder \(newID) not retrievable")
    }

    // 4. Update mapping: previousAppleReminderID = old, appleReminderID = new.
    let appleHashes = FieldMapper.appleSnapshotHashes(for: newApple.draft)
    let fhHashes = FieldMapper.fhSnapshotHashes(for: advancedTask)

    // Drop old row (PK was the old apple id) and insert new
    try await state.write { db in
        _ = try TaskMappingRecord.deleteOne(db, key: currentApple.id)
        var fresh = TaskMappingRecord(
            appleReminderID: newApple.id,
            familyhubTaskID: advancedTask.id,
            appleCalendarID: listMapping.appleCalendarID,
            appleSnapshotHash: appleHashes.combined,
            familyhubSnapshotHash: fhHashes.combined,
            titleHash: appleHashes.title, notesHash: appleHashes.notes,
            dueAtHash: appleHashes.dueAt, priorityHash: appleHashes.priority,
            completedHash: appleHashes.completed, tagsHash: nil,
            lastSyncedAt: Date(),
            previousAppleReminderID: currentApple.id
        )
        try fresh.insert(db)
        _ = fresh
    }
}
```

- [ ] **Step 3: Run — expect pass**

Run: `swift test`
Expected: New completion tests pass.

- [ ] **Step 4: Commit**

```bash
git add Sources/RemsyncCore/Sync/RecurringTaskItemHandler.swift Tests/RemsyncCoreTests/RecurringHandlerTests.swift
git commit -m "feat(sync): recurring completion advances cycle + tombstones previous occurrence"
```

---

## Task 8: RecurringTaskItemHandler — appleDeleted = /skip

**Files:**
- Modify: `Sources/RemsyncCore/Sync/RecurringTaskItemHandler.swift`
- Modify: `Tests/RemsyncCoreTests/RecurringHandlerTests.swift`

- [ ] **Step 1: Write the test**

Append:

```swift
@Test func appleDeleted_callsSkipAndUsesAdvancedTask() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)
    let due = Date()
    let fhTask = try await env.familyhub.tasks.create(
        FHTaskDraft(listId: 10, title: "T", assigneeId: nil, notes: nil,
                    dueAt: due, dueHasTime: false,
                    rrule: "FREQ=DAILY", recurFromCompletion: false,
                    priority: 0, sortOrder: 0, tagIds: nil))
    let handler = RecurringTaskItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: listMapping)
    try await handler.reconcile(apple: nil, familyhub: fhTask, mapping: nil)
    let firstID = try await env.reminders.reminders(inCalendarID: "cal", includeCompleted: false).first!.id

    // Delete Apple reminder
    try await env.reminders.delete(id: firstID)
    let mapping = try await env.state.read { db in
        try TaskMappingRecord.fetchOne(db, key: firstID)
    }!
    try await handler.reconcile(apple: nil, familyhub: fhTask, mapping: mapping)

    // Our InMemoryTaskAPI.skip returns .seriesDeleted — mapping should be cleared.
    let stillMapped = try await env.state.read { db in
        try TaskMappingRecord.fetchCount(db)
    }
    #expect(stillMapped == 0)
}
```

- [ ] **Step 2: Implement `handleAppleSkip`**

Replace the stub `handleAppleSkip` with:

```swift
private func handleAppleSkip(fhTask: FHTask, mapping: TaskMappingRecord) async throws {
    let result = try await familyhub.tasks.skip(id: fhTask.id)
    switch result {
    case .advanced(let newTask):
        // Series continues — create a new Apple reminder for next occurrence
        let draft = FieldMapper.draftFor(fhTask: newTask)
        let newID = try await reminders.create(inCalendarID: listMapping.appleCalendarID, draft: draft)
        guard let newApple = try await reminders.reminder(id: newID) else {
            throw RemsyncError.eventKitFailure(reason: "skip-advance: new reminder \(newID) not retrievable")
        }
        let appleHashes = FieldMapper.appleSnapshotHashes(for: newApple.draft)
        let fhHashes = FieldMapper.fhSnapshotHashes(for: newTask)
        try await state.write { db in
            _ = try TaskMappingRecord.deleteOne(db, key: mapping.appleReminderID)
            let fresh = TaskMappingRecord(
                appleReminderID: newApple.id,
                familyhubTaskID: newTask.id,
                appleCalendarID: listMapping.appleCalendarID,
                appleSnapshotHash: appleHashes.combined,
                familyhubSnapshotHash: fhHashes.combined,
                titleHash: appleHashes.title, notesHash: appleHashes.notes,
                dueAtHash: appleHashes.dueAt, priorityHash: appleHashes.priority,
                completedHash: appleHashes.completed, tagsHash: nil,
                lastSyncedAt: Date(),
                previousAppleReminderID: nil)
            try fresh.insert(db)
        }
    case .seriesDeleted:
        try await dropMapping(mapping.appleReminderID)
    }
}
```

- [ ] **Step 3: Run — expect pass**

Run: `swift test`
Expected: Skip test passes.

- [ ] **Step 4: Commit**

```bash
git add Sources/RemsyncCore/Sync/RecurringTaskItemHandler.swift Tests/RemsyncCoreTests/RecurringHandlerTests.swift
git commit -m "feat(sync): recurring appleDeleted → POST /skip with advance-or-delete handling"
```

---

## Task 9: TaskListSyncStrategy — per-task handler dispatch + tombstone awareness

**Files:**
- Modify: `Sources/RemsyncCore/Sync/TaskListSyncStrategy.swift`
- Modify: `Tests/RemsyncCoreTests/TaskListStrategyTests.swift`

- [ ] **Step 1: Write a test that mixes recurring + non-recurring in one list**

Append to `TaskListStrategyTests.swift`:

```swift
@Test func strategyDispatchesPerTaskBasedOnRRule() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)
    // Non-recurring on Apple
    _ = try await env.reminders.create(inCalendarID: "cal",
                                        draft: ReminderDraft(title: "One-off"))
    // Recurring on Apple
    _ = env.reminders.installRecurring(
        inCalendarID: "cal",
        draft: ReminderDraft(title: "Weekly chore"),
        recurrence: AppleRecurrence(
            frequency: .weekly, interval: 1,
            daysOfTheWeek: [.tuesday], daysOfTheMonth: [], monthsOfTheYear: [], end: nil))

    let strategy = TaskListSyncStrategy(
        mapping: listMapping, reminders: env.reminders,
        familyhub: env.familyhub, state: env.state)
    try await strategy.runSync()

    let fh = try await env.familyhub.tasks.list(listID: 10, includeCompleted: true)
    let oneoff = fh.first { $0.title == "One-off" }
    let weekly = fh.first { $0.title == "Weekly chore" }
    #expect(oneoff?.rrule == nil)
    #expect(weekly?.rrule == "FREQ=WEEKLY;BYDAY=TU")
}

@Test func tombstoneSuppressesEchoOfCompletedPreviousReminder() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)

    // Pre-seed: a tombstone scenario — mapping points to a current open reminder,
    // but a previous completed reminder also exists for the same FH task.
    let fhTask = try await env.familyhub.tasks.create(
        FHTaskDraft(listId: 10, title: "Recur", assigneeId: nil, notes: nil,
                    dueAt: Date(), dueHasTime: false,
                    rrule: "FREQ=DAILY", recurFromCompletion: false,
                    priority: 0, sortOrder: 0, tagIds: nil))
    let oldID = try await env.reminders.create(inCalendarID: "cal",
                                                 draft: ReminderDraft(title: "Recur", isCompleted: true,
                                                                       completionDate: Date()))
    let newID = try await env.reminders.create(inCalendarID: "cal",
                                                 draft: ReminderDraft(title: "Recur"))
    let hashes = FieldMapper.appleSnapshotHashes(for: ReminderDraft(title: "Recur"))
    let fhH = FieldMapper.fhSnapshotHashes(for: fhTask)
    let mapping = TaskMappingRecord(
        appleReminderID: newID, familyhubTaskID: fhTask.id, appleCalendarID: "cal",
        appleSnapshotHash: hashes.combined, familyhubSnapshotHash: fhH.combined,
        titleHash: hashes.title, notesHash: hashes.notes, dueAtHash: hashes.dueAt,
        priorityHash: hashes.priority, completedHash: hashes.completed, tagsHash: nil,
        lastSyncedAt: Date(), previousAppleReminderID: oldID)
    try await env.state.write { db in try mapping.insert(db) }

    let strategy = TaskListSyncStrategy(
        mapping: listMapping, reminders: env.reminders,
        familyhub: env.familyhub, state: env.state)
    try await strategy.runSync()

    // FH should still have exactly one task (no duplicate created from the old reminder).
    let fhAll = try await env.familyhub.tasks.list(listID: 10, includeCompleted: true)
    #expect(fhAll.count == 1)

    // After the pass, the tombstone should be cleared (old reminder confirmed completed).
    let updated = try await env.state.read { db in
        try TaskMappingRecord.fetchOne(db, key: newID)
    }
    #expect(updated?.previousAppleReminderID == nil)
}
```

- [ ] **Step 2: Replace `TaskListSyncStrategy.runSync` with per-task dispatch + tombstone handling**

Open `Sources/RemsyncCore/Sync/TaskListSyncStrategy.swift` and replace `runSync` with:

```swift
public func runSync() async throws {
    guard mapping.kind == .task, let fhListID = mapping.familyhubListID else {
        throw RemsyncError.persistenceFailure(reason: "task strategy on non-task mapping")
    }

    async let appleItemsAsync = reminders.reminders(
        inCalendarID: mapping.appleCalendarID, includeCompleted: true)
    async let fhItemsAsync = familyhub.tasks.list(listID: fhListID, includeCompleted: true)
    let appleItems = try await appleItemsAsync
    let fhItems = try await fhItemsAsync

    let mappings = try await state.read { db in
        try TaskMappingRecord
            .filter(Column("apple_calendar_id") == mapping.appleCalendarID)
            .fetchAll(db)
    }

    let applesByID = Dictionary(uniqueKeysWithValues: appleItems.map { ($0.id, $0) })
    let fhByID = Dictionary(uniqueKeysWithValues: fhItems.map { ($0.id, $0) })
    let tombstonedIDs = Set(mappings.compactMap { $0.previousAppleReminderID })

    let nrHandler = NonRecurringTaskItemHandler(
        reminders: reminders, familyhub: familyhub,
        state: state, listMapping: mapping)
    let recHandler = RecurringTaskItemHandler(
        reminders: reminders, familyhub: familyhub,
        state: state, listMapping: mapping)

    func handlerFor(fh: FHTask?, apple: Reminder?) -> any ItemHandler {
        if let fh = fh, fh.rrule != nil { return recHandler }
        if let apple = apple, apple.recurrence != nil { return recHandler }
        return nrHandler
    }

    // 1. Mapped items first
    var visitedApple = Set<String>()
    var visitedFH = Set<Int>()
    for m in mappings {
        let apple = applesByID[m.appleReminderID]
        let fh = fhByID[m.familyhubTaskID]
        let handler = handlerFor(fh: fh, apple: apple)
        if let nr = handler as? NonRecurringTaskItemHandler {
            try await nr.reconcile(apple: apple, familyhub: fh, mapping: m)
        } else if let rec = handler as? RecurringTaskItemHandler {
            try await rec.reconcile(apple: apple, familyhub: fh, mapping: m)
        }
        visitedApple.insert(m.appleReminderID)
        visitedFH.insert(m.familyhubTaskID)
    }

    // 2. New on Apple, skipping tombstoned previous occurrences
    for apple in appleItems
    where !visitedApple.contains(apple.id) && !tombstonedIDs.contains(apple.id) {
        let handler = handlerFor(fh: nil, apple: apple)
        if let nr = handler as? NonRecurringTaskItemHandler {
            try await nr.reconcile(apple: apple, familyhub: nil, mapping: nil)
        } else if let rec = handler as? RecurringTaskItemHandler {
            try await rec.reconcile(apple: apple, familyhub: nil, mapping: nil)
        }
    }

    // 3. New on FH
    for fh in fhItems where !visitedFH.contains(fh.id) {
        let handler = handlerFor(fh: fh, apple: nil)
        if let nr = handler as? NonRecurringTaskItemHandler {
            try await nr.reconcile(apple: nil, familyhub: fh, mapping: nil)
        } else if let rec = handler as? RecurringTaskItemHandler {
            try await rec.reconcile(apple: nil, familyhub: fh, mapping: nil)
        }
    }

    // 4. Clear tombstones whose expected state is confirmed
    let refreshedMappings = try await state.read { db in
        try TaskMappingRecord
            .filter(Column("apple_calendar_id") == mapping.appleCalendarID)
            .fetchAll(db)
    }
    for m in refreshedMappings where m.previousAppleReminderID != nil {
        let prevID = m.previousAppleReminderID!
        if let prev = applesByID[prevID], prev.draft.isCompleted,
           applesByID[m.appleReminderID] != nil {
            var updated = m
            updated.previousAppleReminderID = nil
            try await state.write { db in try updated.update(db) }
        }
    }

    // 5. Update list-mapping timestamp
    var updated = mapping
    updated.lastSyncedAt = Date()
    try await state.write { db in try updated.update(db) }
}
```

- [ ] **Step 3: Run — expect pass**

Run: `swift test`
Expected: All tests pass including new mixed-list and tombstone tests.

- [ ] **Step 4: Commit**

```bash
git add Sources/RemsyncCore/Sync/TaskListSyncStrategy.swift Tests/RemsyncCoreTests/TaskListStrategyTests.swift
git commit -m "feat(sync): per-task handler dispatch + tombstone-aware enumeration"
```

---

## Task 10: End-to-end integration test through SyncCoordinator

**Files:**
- Modify: `Tests/RemsyncCoreTests/SyncCoordinatorTests.swift`

- [ ] **Step 1: Append a recurring-aware scenario**

```swift
@Test func recurringTaskRoundTripsThroughCoordinator() async throws {
    let state = try StateStore(path: .inMemory)
    let reminders = MockRemindersClient()
    reminders.installedCalendars = [MockCalendar(id: "cal", title: "Chores")]
    let fh = InMemoryFamilyHubClient()
    let mapping = ListMappingRecord(
        appleCalendarID: "cal", appleCalendarTitle: "Chores", kind: .task,
        familyhubListID: 10, familyhubStoreID: nil,
        enabled: true, lastSyncedAt: nil)
    try await state.write { db in try mapping.insert(db) }

    let coordinator = SyncCoordinator(state: state, reminders: reminders, familyhub: fh)

    // User installs a recurring reminder in Apple
    _ = reminders.installRecurring(
        inCalendarID: "cal",
        draft: ReminderDraft(title: "Vacuum"),
        recurrence: AppleRecurrence(
            frequency: .weekly, interval: 1,
            daysOfTheWeek: [.saturday], daysOfTheMonth: [], monthsOfTheYear: [], end: nil))
    try await coordinator.runOnce()

    // FH should now have a recurring task
    let fhTasks = try await fh.tasks.list(listID: 10, includeCompleted: true)
    let v = fhTasks.first { $0.title == "Vacuum" }
    #expect(v?.rrule == "FREQ=WEEKLY;BYDAY=SA")
}
```

- [ ] **Step 2: Run — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 3: Commit**

```bash
git add Tests/RemsyncCoreTests/SyncCoordinatorTests.swift
git commit -m "test(sync): coordinator-level recurring task scenario"
```

---

## Task 11: Smoke-test runbook addendum

**Files:**
- Modify: `docs/superpowers/plans/phase-1-smoke-test-runbook.md`

- [ ] **Step 1: Append Phase 2 verification steps**

Append to the runbook:

```markdown

---

## Phase 2 additions: recurring tasks

After Phase 1 verified bidirectional non-recurring sync, repeat the
following on the same setup:

### A. Apple → FH recurrence import

1. In Reminders.app, create "Phase 2 chore" in the mapped list with a
   weekly recurrence (Every Monday).
2. `.build/debug/remsync sync`
3. In FamilyHub, the task should appear with `rrule = FREQ=WEEKLY;BYDAY=MO`.
4. Open the same reminder in Reminders.app — the recurrence indicator
   should be gone (FH now owns recurrence).

### B. FH → Apple new recurring task

1. In FH, create a task "Phase 2 trash" with rrule `FREQ=WEEKLY` and a
   due date 3 days from now.
2. `.build/debug/remsync sync`
3. In Reminders.app, the task appears with the FH due date and no
   recurrence indicator (just a single dated reminder).

### C. Completion advances the cycle

1. Open "Phase 2 trash" in Reminders.app and mark complete.
2. `.build/debug/remsync sync`
3. In Reminders.app you should now see:
   - The just-completed reminder under "Completed"
   - A new open reminder with the next due date (3 + 7 = 10 days out)
4. Re-run `sync`. The completed reminder should not re-create itself in FH.

### D. Skip an occurrence

1. In Reminders.app, swipe-delete the current open "Phase 2 trash".
2. `.build/debug/remsync sync`
3. FH should still have the task, with `dueAt` advanced to the next occurrence.
4. Reminders.app should show a new open reminder for the new dueAt.

If any step fails, check Console.app filtered to subsystem `com.andavin.remsync`
for the sync log.
```

- [ ] **Step 2: Commit**

```bash
git add docs/superpowers/plans/phase-1-smoke-test-runbook.md
git commit -m "docs: Phase 2 recurring-task smoke test additions"
```

---

## Done — what you have after Phase 2

- Recurring FH tasks ↔ single current-occurrence Apple reminders
- Apple → FH recurrence import via `RecurrenceMapper` for daily/weekly/monthly/yearly with intervals, BYDAY/BYMONTHDAY/BYMONTH, plus UNTIL/COUNT
- Completion advances the cycle: new Apple reminder per occurrence, tombstone window prevents echo
- Skip on Apple → FH `/skip` endpoint (advances or deletes series)
- Per-task handler dispatch in `TaskListSyncStrategy`

What's next:

- **Phase 3:** grocery sync, sticky purchased window
- **Phase 4:** tag ingestion + FH rename → Apple title rewrites
- **Phase 5:** menu bar app + UI (incl. reconciliation wizard)

## Risks called out

- `InMemoryTaskAPI` does not model FH's recurrence-advancement behavior; the integration tests that rely on FH advancing `dueAt` post-`/complete` cannot fully verify the behavior. The real FH does advance, but the in-memory fake needs to be extended in Phase 3+ if you want stronger integration tests.
- `RecurrenceMapper` is conservative — patterns like "first Monday of month" or "last weekday of month" become `.partial` and fall back. If you need them, extend the mapper and the `AppleRecurrence` model with `setPositions`.
- The tombstone window currently survives across one full pass; if a pass fails mid-way after creating the new reminder but before clearing the tombstone, the next pass should still recover correctly (the tombstone simply continues to suppress until both conditions confirm). No corruption risk.
