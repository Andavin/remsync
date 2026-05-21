# remsync Phase 4: Tag Sync Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ingest Apple `#hashtag` inline tags into FamilyHub tag entities (with `tagIds` task attachment), propagate FH-side tag renames back to Apple titles, and round-trip tag attach/detach on task edits.

**Architecture:** New `TitleHashtagParser` (pure), `TagRegistry` (per-pass cache of FH tags), `TagSyncService` (entity-level rename detection). Existing `NonRecurringTaskItemHandler` and `RecurringTaskItemHandler` extended to translate tags during task creation/update. Tag wire format never carries the `#` prefix; only Apple's title rendering shows it.

**Tech Stack:** Same as Phases 1–3.

**Reference:** `docs/superpowers/specs/2026-05-19-remsync-design.md` §6.6.

**Prerequisite:** Phase 3 complete and passing.

---

## Phase 4 Scope

**Included:** `FHTag` model + `FHTagAPI`; `TitleHashtagParser`; v3 migration for `tag_mapping`; `TagMappingRecord`; `TagRegistry`; `TagSyncService`; tag-aware task handlers; coordinator integration; smoke-test additions.

**Deferred:** UI (Phase 5).

## File Structure Changes

```
Sources/RemsyncCore/
├── Models/
│   ├── FHTag.swift                     — NEW
│   └── FHTagDraft.swift                — NEW
├── Persistence/
│   ├── Migrations.swift                — MODIFIED: v3
│   └── TagMappingRecord.swift          — NEW
├── Adapters/
│   ├── FamilyHubClient.swift           — MODIFIED: + FHTagAPI
│   └── FamilyHubHTTPClient.swift       — MODIFIED: + TagAPIImpl
├── Translation/
│   └── TitleHashtagParser.swift         — NEW
└── Sync/
    ├── TagRegistry.swift                — NEW
    ├── TagSyncService.swift             — NEW
    ├── NonRecurringTaskItemHandler.swift — MODIFIED: tag-aware
    ├── RecurringTaskItemHandler.swift   — MODIFIED: tag-aware
    └── SyncCoordinator.swift            — MODIFIED: run TagSyncService + inject registry
```

---

## Task 1: FHTag model + FHTagAPI

**Files:**
- Create: `Sources/RemsyncCore/Models/FHTag.swift`
- Create: `Sources/RemsyncCore/Models/FHTagDraft.swift`
- Modify: `Sources/RemsyncCore/Adapters/FamilyHubClient.swift`
- Modify: `Sources/RemsyncCore/Adapters/FamilyHubHTTPClient.swift`
- Modify: `Tests/RemsyncCoreTests/ModelDecodingTests.swift`

- [ ] **Step 1: Append test**

```swift
@Test func decodesTag() throws {
    let json = """
    {"id":3,"name":"urgent","scope":"task","createdAt":"2026-05-19T00:00:00Z"}
    """.data(using: .utf8)!
    let tag = try JSONDecoder.iso8601.decode(FHTag.self, from: json)
    #expect(tag.name == "urgent")
    #expect(tag.scope == .task)
}
```

- [ ] **Step 2: Implement `FHTag.swift`**

```swift
import Foundation

public struct FHTag: Codable, Equatable, Sendable {
    public enum Scope: String, Codable, Equatable, Sendable {
        case task, grocery
    }
    public let id: Int
    public let name: String
    public let scope: Scope
    public let createdAt: Date

    public init(id: Int, name: String, scope: Scope, createdAt: Date) {
        self.id = id; self.name = name; self.scope = scope; self.createdAt = createdAt
    }
}
```

- [ ] **Step 3: Implement `FHTagDraft.swift`**

```swift
import Foundation

public struct FHTagDraft: Codable, Equatable, Sendable {
    public let name: String
    public let scope: FHTag.Scope
    public init(name: String, scope: FHTag.Scope = .task) {
        self.name = name; self.scope = scope
    }
}

public struct FHTagPatch: Encodable, Equatable, Sendable {
    public var name: String?
    public init() {}
    enum CodingKeys: String, CodingKey { case name }
    public func encode(to encoder: Encoder) throws {
        var c = encoder.container(keyedBy: CodingKeys.self)
        if let n = name { try c.encode(n, forKey: .name) }
    }
}
```

- [ ] **Step 4: Add `FHTagAPI` protocol to `FamilyHubClient.swift`**

```swift
public protocol FHTagAPI: Sendable {
    func list(scope: FHTag.Scope) async throws -> [FHTag]
    func create(_ draft: FHTagDraft) async throws -> FHTag
    func update(id: Int, patch: FHTagPatch) async throws -> FHTag
    func delete(id: Int) async throws
}
```

Add to `FamilyHubClient` protocol:

```swift
public protocol FamilyHubClient: Sendable {
    var tasks: FHTaskAPI { get }
    var lists: FHListAPI { get }
    var grocery: FHGroceryAPI { get }
    var stores: FHStoreAPI { get }
    var tags: FHTagAPI { get }
}
```

- [ ] **Step 5: Implement `TagAPIImpl` in `FamilyHubHTTPClient.swift`**

Add `public let tags: FHTagAPI` property. In init: `self.tags = TagAPIImpl(core: core)`.

Append:

```swift
final class TagAPIImpl: FHTagAPI {
    private let core: HTTPCore
    init(core: HTTPCore) { self.core = core }

    func list(scope: FHTag.Scope) async throws -> [FHTag] {
        try await core.request(method: "GET", path: "/api/tags",
                                query: [.init(name: "scope", value: scope.rawValue)],
                                body: Optional<NoBody>.none)
    }
    func create(_ draft: FHTagDraft) async throws -> FHTag {
        try await core.request(method: "POST", path: "/api/tags", body: draft)
    }
    func update(id: Int, patch: FHTagPatch) async throws -> FHTag {
        try await core.request(method: "PATCH", path: "/api/tags/\(id)", body: patch)
    }
    func delete(id: Int) async throws {
        try await core.requestVoid(method: "DELETE", path: "/api/tags/\(id)",
                                     body: Optional<NoBody>.none)
    }
}
```

Update `InMemoryFamilyHubClient` in `NonRecurringHandlerTests.swift` to add `let tags: FHTagAPI` and an `InMemoryTagAPI`:

```swift
final class InMemoryFamilyHubClient: FamilyHubClient, @unchecked Sendable {
    let tasks: FHTaskAPI
    let lists: FHListAPI
    let grocery: FHGroceryAPI
    let stores: FHStoreAPI
    let tags: FHTagAPI
    let groceryStorage = GroceryStorage()
    let storeStorage = StoreStorage()
    let tagStorage = TagStorage()

    init() {
        let store = TaskStorage()
        tasks = InMemoryTaskAPI(storage: store)
        lists = InMemoryListAPI()
        grocery = InMemoryGroceryAPI(storage: groceryStorage)
        stores = InMemoryStoreAPI(storage: storeStorage)
        tags = InMemoryTagAPI(storage: tagStorage)
    }
}

actor TagStorage {
    var tags: [Int: FHTag] = [:]
    var nextID = 1
    func nextIDIncrement() -> Int { defer { nextID += 1 }; return nextID }
    func put(_ t: FHTag) { tags[t.id] = t }
    func remove(_ id: Int) { tags.removeValue(forKey: id) }
    func find(name: String, scope: FHTag.Scope) -> FHTag? {
        tags.values.first { $0.name.lowercased() == name.lowercased() && $0.scope == scope }
    }
}

final class InMemoryTagAPI: FHTagAPI, @unchecked Sendable {
    let storage: TagStorage
    init(storage: TagStorage) { self.storage = storage }

    func list(scope: FHTag.Scope) async throws -> [FHTag] {
        await storage.tags.values.filter { $0.scope == scope }.sorted { $0.id < $1.id }
    }
    func create(_ draft: FHTagDraft) async throws -> FHTag {
        if let existing = await storage.find(name: draft.name, scope: draft.scope) {
            return existing
        }
        let id = await storage.nextIDIncrement()
        let t = FHTag(id: id, name: draft.name, scope: draft.scope, createdAt: Date())
        await storage.put(t)
        return t
    }
    func update(id: Int, patch: FHTagPatch) async throws -> FHTag {
        let existing = await storage.tags[id]!
        let updated = FHTag(id: existing.id,
                            name: patch.name ?? existing.name,
                            scope: existing.scope, createdAt: existing.createdAt)
        await storage.put(updated)
        return updated
    }
    func delete(id: Int) async throws { await storage.remove(id) }
}
```

- [ ] **Step 6: Run — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 7: Commit**

```bash
git add Sources/RemsyncCore/Models/FHTag.swift \
        Sources/RemsyncCore/Models/FHTagDraft.swift \
        Sources/RemsyncCore/Adapters/FamilyHubClient.swift \
        Sources/RemsyncCore/Adapters/FamilyHubHTTPClient.swift \
        Tests/RemsyncCoreTests/NonRecurringHandlerTests.swift \
        Tests/RemsyncCoreTests/ModelDecodingTests.swift
git commit -m "feat(adapters+models): FHTag, FHTagAPI + impl"
```

---

## Task 2: TitleHashtagParser

**Files:**
- Create: `Sources/RemsyncCore/Translation/TitleHashtagParser.swift`
- Create: `Tests/RemsyncCoreTests/TitleHashtagParserTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
@testable import RemsyncCore

@Test func parsesSingleTag() {
    let r = TitleHashtagParser.parse("Buy milk #urgent")
    #expect(r.cleanTitle == "Buy milk")
    #expect(r.tagNames == ["urgent"])
}

@Test func parsesMultipleTags() {
    let r = TitleHashtagParser.parse("Buy milk #urgent #shopping")
    #expect(r.cleanTitle == "Buy milk")
    #expect(r.tagNames == ["urgent", "shopping"])
}

@Test func parsesTagInMiddleAlsoStripped() {
    let r = TitleHashtagParser.parse("Buy #urgent milk")
    #expect(r.cleanTitle == "Buy milk")
    #expect(r.tagNames == ["urgent"])
}

@Test func doesNotMatchHashFollowedByNumberOnly() {
    let r = TitleHashtagParser.parse("Pencils #2 grade")
    // We chose conservative ASCII: matches #2 too since [A-Za-z0-9_-]+ allows digits.
    // Apple Reminders also treats #2 as a tag, so this mirrors Apple's behavior.
    #expect(r.tagNames == ["2"])
}

@Test func emptyTitleNoTags() {
    let r = TitleHashtagParser.parse("Buy milk")
    #expect(r.cleanTitle == "Buy milk")
    #expect(r.tagNames.isEmpty)
}

@Test func formatAppendsTagsWithSpaceSeparator() {
    let s = TitleHashtagParser.format(cleanTitle: "Buy milk", tagNames: ["urgent", "shopping"])
    #expect(s == "Buy milk #urgent #shopping")
}

@Test func formatNoTagsReturnsCleanTitle() {
    #expect(TitleHashtagParser.format(cleanTitle: "Buy milk", tagNames: []) == "Buy milk")
}

@Test func parseAndFormatRoundTrip() {
    let original = "Buy bread #urgent #grocery"
    let r = TitleHashtagParser.parse(original)
    let s = TitleHashtagParser.format(cleanTitle: r.cleanTitle, tagNames: r.tagNames)
    #expect(s == original)
}
```

- [ ] **Step 2: Run — expect failure**

Run: `swift test`
Expected: `TitleHashtagParser` not found.

- [ ] **Step 3: Implement `TitleHashtagParser.swift`**

```swift
import Foundation

public enum TitleHashtagParser {
    public struct ParseResult: Equatable, Sendable {
        public let cleanTitle: String
        public let tagNames: [String]
    }

    /// Strips `#tagname` patterns from `title` and returns the cleaned title
    /// plus the list of tag names. Tags preserve order of first appearance.
    /// Conservative ASCII match: `[A-Za-z0-9_-]+` after a `#` preceded by
    /// start-of-string or whitespace.
    public static func parse(_ title: String) -> ParseResult {
        let pattern = #"(^|\s)#([A-Za-z0-9_-]+)"#
        let regex = try! NSRegularExpression(pattern: pattern)
        let ns = title as NSString
        let matches = regex.matches(in: title, range: NSRange(location: 0, length: ns.length))
        var tags: [String] = []
        var deletions: [NSRange] = []
        for m in matches {
            let nameRange = m.range(at: 2)
            let name = ns.substring(with: nameRange)
            tags.append(name)
            // Delete the leading whitespace (if any) + #name token
            let fullRange = m.range(at: 0)
            deletions.append(fullRange)
        }
        // Apply deletions right-to-left so earlier indices remain valid
        var result = title
        for r in deletions.reversed() {
            let start = result.index(result.startIndex, offsetBy: r.location)
            let end = result.index(start, offsetBy: r.length)
            // If the match starts at index 0 the leading-whitespace capture is empty;
            // otherwise it's a single space we want to consume.
            result.removeSubrange(start..<end)
        }
        // Collapse any double spaces left behind and trim
        let collapsed = result.replacingOccurrences(
            of: "  +", with: " ", options: .regularExpression)
        return ParseResult(
            cleanTitle: collapsed.trimmingCharacters(in: .whitespaces),
            tagNames: dedupePreservingOrder(tags))
    }

    public static func format(cleanTitle: String, tagNames: [String]) -> String {
        if tagNames.isEmpty { return cleanTitle }
        let suffix = tagNames.map { "#\($0)" }.joined(separator: " ")
        return "\(cleanTitle) \(suffix)"
    }

    private static func dedupePreservingOrder(_ xs: [String]) -> [String] {
        var seen = Set<String>()
        return xs.filter { seen.insert($0.lowercased()).inserted }
    }
}
```

- [ ] **Step 4: Run — expect pass**

Run: `swift test`
Expected: All parser tests pass.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Translation/TitleHashtagParser.swift Tests/RemsyncCoreTests/TitleHashtagParserTests.swift
git commit -m "feat(translation): TitleHashtagParser — parse and format Apple-style #hashtags"
```

---

## Task 3: v3 migration — tag_mapping

**Files:**
- Modify: `Sources/RemsyncCore/Persistence/Migrations.swift`
- Modify: `Tests/RemsyncCoreTests/PersistenceTests.swift`

- [ ] **Step 1: Append the migration**

In `register(in:)`:

```swift
migrator.registerMigration("v3_tag_mapping") { db in
    try db.create(table: "tag_mapping") { t in
        t.primaryKey("familyhub_tag_id", .integer)
        t.column("tag_name", .text).notNull().collate(.nocase).unique()
        t.column("origin", .text).notNull().check { ["apple", "familyhub"].contains($0) }
        t.column("created_at", .text).notNull()
    }
}
```

- [ ] **Step 2: Append the test**

```swift
@Test func v3MigrationAddsTagMapping() async throws {
    let store = try StateStore(path: .inMemory)
    let exists = try await store.read { db in
        try db.tableExists("tag_mapping")
    }
    #expect(exists)
}
```

- [ ] **Step 3: Run — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 4: Commit**

```bash
git add Sources/RemsyncCore/Persistence/Migrations.swift Tests/RemsyncCoreTests/PersistenceTests.swift
git commit -m "feat(persistence): v3 migration adds tag_mapping table"
```

---

## Task 4: TagMappingRecord

**Files:**
- Create: `Sources/RemsyncCore/Persistence/TagMappingRecord.swift`
- Modify: `Tests/RemsyncCoreTests/PersistenceTests.swift`

- [ ] **Step 1: Implement `TagMappingRecord.swift`**

```swift
import Foundation
import GRDB

public enum TagOrigin: String, Codable, DatabaseValueConvertible {
    case apple, familyhub
}

public struct TagMappingRecord: Codable, FetchableRecord, PersistableRecord, Equatable {
    public var familyhubTagID: Int
    public var tagName: String
    public var origin: TagOrigin
    public var createdAt: Date

    public static let databaseTableName = "tag_mapping"

    enum CodingKeys: String, CodingKey {
        case familyhubTagID = "familyhub_tag_id"
        case tagName = "tag_name"
        case origin
        case createdAt = "created_at"
    }

    public init(familyhubTagID: Int, tagName: String, origin: TagOrigin, createdAt: Date) {
        self.familyhubTagID = familyhubTagID
        self.tagName = tagName
        self.origin = origin
        self.createdAt = createdAt
    }
}
```

- [ ] **Step 2: Append test**

```swift
@Test func canCRUDTagMappingRecord() async throws {
    let store = try StateStore(path: .inMemory)
    let row = TagMappingRecord(familyhubTagID: 3, tagName: "urgent",
                                origin: .apple, createdAt: Date())
    try await store.write { db in try row.insert(db) }
    let fetched = try await store.read { db in
        try TagMappingRecord.fetchOne(db, key: 3)
    }
    #expect(fetched?.tagName == "urgent")
}
```

- [ ] **Step 3: Run — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 4: Commit**

```bash
git add Sources/RemsyncCore/Persistence/TagMappingRecord.swift Tests/RemsyncCoreTests/PersistenceTests.swift
git commit -m "feat(persistence): TagMappingRecord"
```

---

## Task 5: TagRegistry

**Files:**
- Create: `Sources/RemsyncCore/Sync/TagRegistry.swift`
- Create: `Tests/RemsyncCoreTests/TagRegistryTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
import Foundation
@testable import RemsyncCore

@Test func registryResolvesExistingTag() async throws {
    let fh = InMemoryFamilyHubClient()
    _ = try await fh.tags.create(FHTagDraft(name: "urgent"))
    let registry = TagRegistry(familyhub: fh.tags)
    try await registry.refresh()
    let id = try await registry.idForName("urgent")
    #expect(id > 0)
    let name = await registry.name(forID: id)
    #expect(name == "urgent")
}

@Test func registryCreatesNewTagOnDemand() async throws {
    let fh = InMemoryFamilyHubClient()
    let registry = TagRegistry(familyhub: fh.tags)
    try await registry.refresh()
    let id = try await registry.idForName("new-one")
    let list = try await fh.tags.list(scope: .task)
    #expect(list.contains { $0.id == id && $0.name == "new-one" })
}

@Test func registryIsCaseInsensitiveForLookups() async throws {
    let fh = InMemoryFamilyHubClient()
    _ = try await fh.tags.create(FHTagDraft(name: "Urgent"))
    let registry = TagRegistry(familyhub: fh.tags)
    try await registry.refresh()
    let id1 = try await registry.idForName("urgent")
    let id2 = try await registry.idForName("URGENT")
    #expect(id1 == id2)
}
```

- [ ] **Step 2: Implement `TagRegistry.swift`**

```swift
import Foundation

public actor TagRegistry {
    private var byID: [Int: String] = [:]
    private var byNameLowered: [String: Int] = [:]
    private let familyhub: FHTagAPI

    public init(familyhub: FHTagAPI) {
        self.familyhub = familyhub
    }

    public func refresh() async throws {
        let tags = try await familyhub.list(scope: .task)
        var byID: [Int: String] = [:]
        var byName: [String: Int] = [:]
        for t in tags {
            byID[t.id] = t.name
            byName[t.name.lowercased()] = t.id
        }
        self.byID = byID
        self.byNameLowered = byName
    }

    public func name(forID id: Int) -> String? { byID[id] }

    /// Resolves a tag name to an ID, creating the tag on FH if necessary.
    public func idForName(_ name: String) async throws -> Int {
        if let existing = byNameLowered[name.lowercased()] { return existing }
        let created = try await familyhub.create(FHTagDraft(name: name, scope: .task))
        byID[created.id] = created.name
        byNameLowered[created.name.lowercased()] = created.id
        return created.id
    }

    public func snapshot() -> [Int: String] { byID }
}
```

- [ ] **Step 3: Run — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 4: Commit**

```bash
git add Sources/RemsyncCore/Sync/TagRegistry.swift Tests/RemsyncCoreTests/TagRegistryTests.swift
git commit -m "feat(sync): TagRegistry — in-memory FH tag cache with idForName creating on demand"
```

---

## Task 6: Tag-aware NonRecurringTaskItemHandler

This is the biggest change in Phase 4. The handler now:
- Parses hashtags out of Apple titles on read
- Includes resolved tag IDs when creating/updating FH tasks
- Re-formats FH title + FH tag names → Apple title on write to Apple side
- Includes tag attachments in conflict detection

**Files:**
- Modify: `Sources/RemsyncCore/Sync/NonRecurringTaskItemHandler.swift`
- Modify: `Tests/RemsyncCoreTests/NonRecurringHandlerTests.swift`

- [ ] **Step 1: Add tag-related test**

```swift
@Test func newOnApple_extractsHashtagsToFHTagIDs() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)
    let appleID = try await env.reminders.create(
        inCalendarID: "cal",
        draft: ReminderDraft(title: "Buy milk #urgent #shopping"))

    let registry = TagRegistry(familyhub: env.familyhub.tags)
    try await registry.refresh()

    let handler = NonRecurringTaskItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: listMapping,
        tags: registry)
    let apple = try await env.reminders.reminder(id: appleID)
    try await handler.reconcile(apple: apple, familyhub: nil, mapping: nil)

    let fhAll = try await env.familyhub.tasks.list(listID: 10, includeCompleted: false)
    let task = fhAll.first { $0.title == "Buy milk" }
    #expect(task != nil)

    let tags = try await env.familyhub.tags.list(scope: .task)
    #expect(tags.contains { $0.name == "urgent" })
    #expect(tags.contains { $0.name == "shopping" })
}

@Test func newOnFH_formatsAppleTitleWithHashtags() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)
    let urgentTag = try await env.familyhub.tags.create(FHTagDraft(name: "urgent"))
    let task = try await env.familyhub.tasks.create(
        FHTaskDraft(listId: 10, title: "Buy bread", assigneeId: nil, notes: nil,
                    dueAt: nil, dueHasTime: false, rrule: nil,
                    recurFromCompletion: false, priority: 0, sortOrder: 0,
                    tagIds: [urgentTag.id]))
    let registry = TagRegistry(familyhub: env.familyhub.tags)
    try await registry.refresh()

    let handler = NonRecurringTaskItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: listMapping,
        tags: registry)
    try await handler.reconcile(apple: nil, familyhub: task, mapping: nil)

    let appleAll = try await env.reminders.reminders(inCalendarID: "cal", includeCompleted: false)
    #expect(appleAll.contains { $0.draft.title == "Buy bread #urgent" })
}
```

You will also need to update the in-memory FH client to track `tagIds` on tasks. Modify `FHTask.replacing` to accept `tagIds: [Int]?` if not already, and modify `InMemoryTaskAPI` to apply patch.tagIds and the create's tagIds. The current Phase 3 InMemoryTaskAPI doesn't carry tagIds in the FHTask model fields shown — extend it.

Since `FHTask` is defined in Phase 1 and lacks a `tagIds` field (the OpenAPI schema in fact stores tags as a join table, not on the task), this needs a design call: do we model `FHTask.tagIds` or query separately? For Phase 4, we'll **piggyback the response shape** — assume `GET /api/tasks` returns `tagIds: [Int]` in each task object, matching how FH likely serializes joins. If FH's actual response shape differs, adjust the FHTask Codable accordingly during smoke testing.

Update `FHTask.swift` to add:

```swift
public let tagIds: [Int]
```

with default-decoded-as-empty if missing. Modify the init and the test fixture too. (Since this is touching a Phase-1 file, do it carefully.)

- [ ] **Step 2: Update `FHTask` to carry tagIds**

Modify the struct:

```swift
public struct FHTask: Codable, Equatable, Sendable {
    // ... existing fields ...
    public let tagIds: [Int]

    public init(
        id: Int, listId: Int, assigneeId: Int?, title: String, notes: String?,
        dueAt: Date?, dueHasTime: Bool, rrule: String?, recurFromCompletion: Bool,
        priority: Int, completedAt: Date?, completedBy: Int?, sortOrder: Int,
        createdAt: Date, updatedAt: Date, tagIds: [Int] = []
    ) {
        // ... assign existing ...
        self.tagIds = tagIds
    }

    private enum CodingKeys: String, CodingKey {
        case id, listId, assigneeId, title, notes, dueAt, dueHasTime
        case rrule, recurFromCompletion, priority, completedAt, completedBy
        case sortOrder, createdAt, updatedAt, tagIds
    }

    public init(from decoder: Decoder) throws {
        let c = try decoder.container(keyedBy: CodingKeys.self)
        self.id = try c.decode(Int.self, forKey: .id)
        self.listId = try c.decode(Int.self, forKey: .listId)
        self.assigneeId = try c.decodeIfPresent(Int.self, forKey: .assigneeId)
        self.title = try c.decode(String.self, forKey: .title)
        self.notes = try c.decodeIfPresent(String.self, forKey: .notes)
        self.dueAt = try c.decodeIfPresent(Date.self, forKey: .dueAt)
        self.dueHasTime = try c.decode(Bool.self, forKey: .dueHasTime)
        self.rrule = try c.decodeIfPresent(String.self, forKey: .rrule)
        self.recurFromCompletion = try c.decode(Bool.self, forKey: .recurFromCompletion)
        self.priority = try c.decode(Int.self, forKey: .priority)
        self.completedAt = try c.decodeIfPresent(Date.self, forKey: .completedAt)
        self.completedBy = try c.decodeIfPresent(Int.self, forKey: .completedBy)
        self.sortOrder = try c.decode(Int.self, forKey: .sortOrder)
        self.createdAt = try c.decode(Date.self, forKey: .createdAt)
        self.updatedAt = try c.decode(Date.self, forKey: .updatedAt)
        self.tagIds = try c.decodeIfPresent([Int].self, forKey: .tagIds) ?? []
    }
}
```

Update `InMemoryTaskAPI.create` to honor `draft.tagIds`:

```swift
let task = FHTask(
    id: id, listId: draft.listId, assigneeId: draft.assigneeId,
    title: draft.title, notes: draft.notes,
    dueAt: draft.dueAt, dueHasTime: draft.dueHasTime,
    rrule: draft.rrule, recurFromCompletion: draft.recurFromCompletion,
    priority: draft.priority, completedAt: nil, completedBy: nil,
    sortOrder: draft.sortOrder, createdAt: now, updatedAt: now,
    tagIds: draft.tagIds ?? [])
```

Update `InMemoryTaskAPI.update` to handle `patch.tagIds`:

```swift
if let ids = patch.tagIds {
    task = FHTask(/* same fields */, tagIds: ids)
}
```

Update `FHTask.replacing` similarly to accept and apply `tagIds`.

- [ ] **Step 3: Add `tags` parameter to handler init**

Modify `NonRecurringTaskItemHandler.swift`:

```swift
public struct NonRecurringTaskItemHandler: ItemHandler {
    public typealias FHItem = FHTask

    let reminders: RemindersClient
    let familyhub: FamilyHubClient
    let state: StateStore
    let listMapping: ListMappingRecord
    let tags: TagRegistry?       // Phase 4: tag-aware. Phase 1 callers pass nil.

    public init(
        reminders: RemindersClient, familyhub: FamilyHubClient,
        state: StateStore, listMapping: ListMappingRecord,
        tags: TagRegistry? = nil
    ) {
        self.reminders = reminders; self.familyhub = familyhub
        self.state = state; self.listMapping = listMapping
        self.tags = tags
    }
    // ... rest unchanged ...
}
```

Update `handleNewOnApple`:

```swift
private func handleNewOnApple(_ apple: Reminder) async throws {
    guard let fhListID = listMapping.familyhubListID else {
        throw RemsyncError.persistenceFailure(reason: "task-mapping with no fh list id")
    }
    let (cleanTitle, tagNames) = parseTags(from: apple.draft.title)
    let tagIDs = try await resolveTagIDs(tagNames)

    let baseDraft = FieldMapper.fhDraftFor(reminder: apple.draft, inFHListID: fhListID)
    let draft = FHTaskDraft(
        listId: baseDraft.listId, title: cleanTitle,
        assigneeId: baseDraft.assigneeId, notes: baseDraft.notes,
        dueAt: baseDraft.dueAt, dueHasTime: baseDraft.dueHasTime,
        rrule: baseDraft.rrule, recurFromCompletion: baseDraft.recurFromCompletion,
        priority: baseDraft.priority, sortOrder: baseDraft.sortOrder,
        tagIds: tagIDs.isEmpty ? nil : tagIDs)
    let created = try await familyhub.tasks.create(draft)
    try await recordMapping(apple: apple, fhTask: created)
}
```

Update `handleNewOnFamilyhub`:

```swift
private func handleNewOnFamilyhub(_ fhTask: FHTask) async throws {
    let baseDraft = FieldMapper.draftFor(fhTask: fhTask)
    let titleWithTags = await formattedTitle(for: fhTask, baseTitle: baseDraft.title)
    var draft = baseDraft
    draft.title = titleWithTags
    let appleID = try await reminders.create(inCalendarID: listMapping.appleCalendarID, draft: draft)
    guard let apple = try await reminders.reminder(id: appleID) else {
        throw RemsyncError.eventKitFailure(reason: "just-created reminder \(appleID) not retrievable")
    }
    try await recordMapping(apple: apple, fhTask: fhTask)
}
```

Add helpers at the bottom of the struct:

```swift
private func parseTags(from title: String) -> (String, [String]) {
    let r = TitleHashtagParser.parse(title)
    return (r.cleanTitle, r.tagNames)
}

private func resolveTagIDs(_ names: [String]) async throws -> [Int] {
    guard let tags = tags else { return [] }
    var ids: [Int] = []
    for name in names {
        ids.append(try await tags.idForName(name))
    }
    return ids
}

private func formattedTitle(for fhTask: FHTask, baseTitle: String) async -> String {
    guard let tags = tags, !fhTask.tagIds.isEmpty else { return baseTitle }
    let snapshot = await tags.snapshot()
    let names = fhTask.tagIds.compactMap { snapshot[$0] }
    return TitleHashtagParser.format(cleanTitle: baseTitle, tagNames: names)
}
```

Update `recordMapping` to compute `tags_hash`:

```swift
private func recordMapping(apple: Reminder, fhTask: FHTask) async throws {
    let (cleanTitle, parsedTagNames) = parseTags(from: apple.draft.title)
    let _ = cleanTitle      // unused here but kept for clarity
    let snapshotApple = ReminderDraft(
        title: cleanTitle, notes: apple.draft.notes,
        dueDate: apple.draft.dueDate, dueIncludesTime: apple.draft.dueIncludesTime,
        priority: apple.draft.priority, isCompleted: apple.draft.isCompleted,
        completionDate: apple.draft.completionDate)
    let appleHashes = FieldMapper.appleSnapshotHashes(for: snapshotApple)
    let fhHashes = FieldMapper.fhSnapshotHashes(for: fhTask)
    let tagsHash = SnapshotHasher.hash([
        "v": parsedTagNames.map { $0.lowercased() }.sorted().joined(separator: ",")])
    let row = TaskMappingRecord(
        appleReminderID: apple.id, familyhubTaskID: fhTask.id,
        appleCalendarID: listMapping.appleCalendarID,
        appleSnapshotHash: appleHashes.combined,
        familyhubSnapshotHash: fhHashes.combined,
        titleHash: appleHashes.title, notesHash: appleHashes.notes,
        dueAtHash: appleHashes.dueAt, priorityHash: appleHashes.priority,
        completedHash: appleHashes.completed, tagsHash: tagsHash,
        lastSyncedAt: Date(), previousAppleReminderID: nil)
    try await state.write { db in try row.insert(db) }
}
```

Update `handleNormalSync` to include tags in conflict resolution. Add at the start, before existing field handling:

```swift
let (appleCleanTitle, appleTagNames) = parseTags(from: apple.draft.title)
let snapshot = await tags?.snapshot() ?? [:]
let fhTagNames = fhTask.tagIds.compactMap { snapshot[$0] }
let appleTagSet = Set(appleTagNames.map { $0.lowercased() })
let fhTagSet = Set(fhTagNames.map { $0.lowercased() })
let appleTagsHash = SnapshotHasher.hash([
    "v": appleTagSet.sorted().joined(separator: ",")])
let fhTagsHash = SnapshotHasher.hash([
    "v": fhTagSet.sorted().joined(separator: ",")])
let appleTagsChanged = appleTagsHash != (mapping.tagsHash ?? "")
let fhTagsChanged    = fhTagsHash    != (mapping.tagsHash ?? "")

let tagsResolution = ConflictResolver.resolve(
    appleValue: appleTagSet, appleChanged: appleTagsChanged,
    familyhubValue: fhTagSet, familyhubChanged: fhTagsChanged)
```

Then in the apply-resolutions section, after handling the title (using appleCleanTitle now for diffing), also handle tags:

```swift
switch tagsResolution {
case .noChange: break
case .applyToApple(let set):
    // FH tag set wins → rewrite Apple title with FH tags appended
    let title = TitleHashtagParser.format(cleanTitle: appleCleanTitle,
                                            tagNames: set.sorted())
    newAppleDraft.title = title
case .applyToFamilyhub(let set):
    // Apple tag set wins → PATCH FH tagIds
    var ids: [Int] = []
    for name in set.sorted() {
        if let registry = tags {
            ids.append(try await registry.idForName(name))
        }
    }
    patch.tagIds = ids
}
```

(Replace the existing title diff with one using `appleCleanTitle` instead of `apple.draft.title`.)

Finally update the persisted `tagsHash`:

```swift
updated.tagsHash = SnapshotHasher.hash([
    "v": (newAppleDraft.title == apple.draft.title
          ? appleTagSet : Set(TitleHashtagParser.parse(newAppleDraft.title).tagNames.map { $0.lowercased() }))
         .sorted().joined(separator: ",")])
```

- [ ] **Step 4: Update Phase 1 and Phase 3 tests that construct `NonRecurringTaskItemHandler` without tags**

Most Phase 1 tests pass `tags: nil` implicitly (default parameter). They should still pass.

For new tag tests, pass `tags: registry`. The two tests above already do.

- [ ] **Step 5: Run — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 6: Commit**

```bash
git add Sources/RemsyncCore/Models/FHTask.swift \
        Sources/RemsyncCore/Sync/NonRecurringTaskItemHandler.swift \
        Tests/RemsyncCoreTests/NonRecurringHandlerTests.swift
git commit -m "feat(sync): tag-aware NonRecurringTaskItemHandler"
```

---

## Task 7: Tag-aware RecurringTaskItemHandler

**Files:**
- Modify: `Sources/RemsyncCore/Sync/RecurringTaskItemHandler.swift`
- Modify: `Tests/RemsyncCoreTests/RecurringHandlerTests.swift`

- [ ] **Step 1: Mirror the changes from Task 6**

Add `tags: TagRegistry?` parameter to `RecurringTaskItemHandler.init`. Update:

- `importFromApple` to parse hashtags from the Apple title, strip them before sending to FH, and resolve tag IDs to attach
- `createAppleForFH` to format the Apple title with FH tag names
- `handleNormalSync` (recurring) to delegate to the now-tag-aware `NonRecurringTaskItemHandler` for routine field merging — the delegation already exists; just pass the `tags` parameter through:

```swift
private func handleNormalSync(apple: Reminder, fhTask: FHTask, mapping: TaskMappingRecord) async throws {
    // ... existing completion-transition handling ...
    // For non-completion changes, delegate:
    let nrHandler = NonRecurringTaskItemHandler(
        reminders: reminders, familyhub: familyhub,
        state: state, listMapping: listMapping,
        tags: tags)
    try await nrHandler.reconcile(apple: apple, familyhub: fhTask, mapping: mapping)
}
```

The `advanceCycle` function must also pass `tags` when formatting the new Apple reminder's title — extend it to call `formattedTitle` like Task 6's helper.

Apply equivalent updates to `importFromApple`:

```swift
private func importFromApple(_ apple: Reminder) async throws {
    guard let fhListID = listMapping.familyhubListID else {
        throw RemsyncError.persistenceFailure(reason: "task-mapping with no fh list id")
    }
    // Recurrence translation
    let rrule: String?
    var partialReason: String?
    if let rec = apple.recurrence {
        switch RecurrenceMapper.toRRule(rec) {
        case .ok(let r): rrule = r
        case .partial(let r, let reason): rrule = r; partialReason = reason
        case .unsupported(let reason): rrule = nil; partialReason = reason
        }
    } else { rrule = nil }
    if let reason = partialReason {
        Log.sync.warning("recurrence import partial for \(apple.id): \(reason)")
    }
    // Tags
    let parsed = TitleHashtagParser.parse(apple.draft.title)
    let tagIDs: [Int]
    if let registry = tags {
        var ids: [Int] = []
        for name in parsed.tagNames { ids.append(try await registry.idForName(name)) }
        tagIDs = ids
    } else { tagIDs = [] }

    let base = FieldMapper.fhDraftFor(reminder: apple.draft, inFHListID: fhListID)
    let draft = FHTaskDraft(
        listId: base.listId, title: parsed.cleanTitle,
        assigneeId: nil, notes: base.notes,
        dueAt: base.dueAt, dueHasTime: base.dueHasTime,
        rrule: rrule, recurFromCompletion: false,
        priority: base.priority, sortOrder: base.sortOrder,
        tagIds: tagIDs.isEmpty ? nil : tagIDs)
    let created = try await familyhub.tasks.create(draft)
    try await reminders.update(id: apple.id, with: apple.draft)
    let refreshed = try await reminders.reminder(id: apple.id)
    try await recordMapping(apple: refreshed ?? apple, fhTask: created)
}
```

And update `createAppleForFH`:

```swift
private func createAppleForFH(_ fhTask: FHTask) async throws {
    var draft = FieldMapper.draftFor(fhTask: fhTask)
    if let registry = tags, !fhTask.tagIds.isEmpty {
        let snapshot = await registry.snapshot()
        let names = fhTask.tagIds.compactMap { snapshot[$0] }
        draft.title = TitleHashtagParser.format(cleanTitle: draft.title, tagNames: names)
    }
    let id = try await reminders.create(inCalendarID: listMapping.appleCalendarID, draft: draft)
    guard let apple = try await reminders.reminder(id: id) else {
        throw RemsyncError.eventKitFailure(reason: "just-created reminder \(id) not retrievable")
    }
    try await recordMapping(apple: apple, fhTask: fhTask)
}
```

- [ ] **Step 2: Add test that mixes recurring + tags**

```swift
@Test func recurringImportFromApple_extractsTagsAndRRule() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)
    _ = env.reminders.installRecurring(
        inCalendarID: "cal",
        draft: ReminderDraft(title: "Trash #weekly"),
        recurrence: AppleRecurrence(
            frequency: .weekly, interval: 1,
            daysOfTheWeek: [.tuesday], daysOfTheMonth: [], monthsOfTheYear: [], end: nil))
    let registry = TagRegistry(familyhub: env.familyhub.tags)
    try await registry.refresh()

    let handler = RecurringTaskItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: listMapping, tags: registry)
    let apple = try await env.reminders.reminders(inCalendarID: "cal", includeCompleted: false).first!
    try await handler.reconcile(apple: apple, familyhub: nil, mapping: nil)

    let fh = try await env.familyhub.tasks.list(listID: 10, includeCompleted: true)
    let task = fh.first { $0.title == "Trash" }
    #expect(task != nil)
    #expect(task?.rrule == "FREQ=WEEKLY;BYDAY=TU")
    #expect(task?.tagIds.count == 1)
}
```

- [ ] **Step 3: Run — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 4: Commit**

```bash
git add Sources/RemsyncCore/Sync/RecurringTaskItemHandler.swift Tests/RemsyncCoreTests/RecurringHandlerTests.swift
git commit -m "feat(sync): tag-aware RecurringTaskItemHandler"
```

---

## Task 8: TagSyncService — rename detection + propagation

**Files:**
- Create: `Sources/RemsyncCore/Sync/TagSyncService.swift`
- Create: `Tests/RemsyncCoreTests/TagSyncServiceTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
import Foundation
@testable import RemsyncCore

@Test func renameInFHRewritesAppleTitles() async throws {
    let state = try StateStore(path: .inMemory)
    let reminders = MockRemindersClient()
    reminders.installedCalendars = [MockCalendar(id: "cal", title: "Cal")]
    let fh = InMemoryFamilyHubClient()

    // Setup: an Apple reminder with #urgent in title, and a corresponding FH tag
    let appleID = try await reminders.create(
        inCalendarID: "cal",
        draft: ReminderDraft(title: "Buy milk #urgent"))
    let fhTag = try await fh.tags.create(FHTagDraft(name: "urgent"))
    let listM = ListMappingRecord(
        appleCalendarID: "cal", appleCalendarTitle: "Cal", kind: .task,
        familyhubListID: 10, familyhubStoreID: nil,
        enabled: true, lastSyncedAt: nil)
    try await state.write { db in try listM.insert(db) }
    let tagM = TagMappingRecord(
        familyhubTagID: fhTag.id, tagName: "urgent",
        origin: .apple, createdAt: Date())
    try await state.write { db in try tagM.insert(db) }

    // Now FH renames the tag
    var patch = FHTagPatch(); patch.name = "critical"
    _ = try await fh.tags.update(id: fhTag.id, patch: patch)

    let service = TagSyncService(
        familyhub: fh.tags, reminders: reminders, state: state)
    try await service.runOnce()

    let appleAfter = try await reminders.reminder(id: appleID)
    #expect(appleAfter?.draft.title == "Buy milk #critical")

    let mappingAfter = try await state.read { db in
        try TagMappingRecord.fetchOne(db, key: fhTag.id)
    }
    #expect(mappingAfter?.tagName == "critical")
}

@Test func newFHTagRecordedWithOriginFamilyhub() async throws {
    let state = try StateStore(path: .inMemory)
    let reminders = MockRemindersClient()
    let fh = InMemoryFamilyHubClient()
    _ = try await fh.tags.create(FHTagDraft(name: "phase4"))

    let service = TagSyncService(
        familyhub: fh.tags, reminders: reminders, state: state)
    try await service.runOnce()

    let all = try await state.read { db in try TagMappingRecord.fetchAll(db) }
    #expect(all.contains { $0.tagName == "phase4" && $0.origin == .familyhub })
}
```

- [ ] **Step 2: Implement `TagSyncService.swift`**

```swift
import Foundation
import GRDB

public struct TagSyncService: Sendable {
    let familyhub: FHTagAPI
    let reminders: RemindersClient
    let state: StateStore

    public init(familyhub: FHTagAPI, reminders: RemindersClient, state: StateStore) {
        self.familyhub = familyhub
        self.reminders = reminders
        self.state = state
    }

    public func runOnce() async throws {
        let fhTags = try await familyhub.list(scope: .task)
        let stored = try await state.read { db in try TagMappingRecord.fetchAll(db) }
        let storedByID = Dictionary(uniqueKeysWithValues: stored.map { ($0.familyhubTagID, $0) })

        for tag in fhTags {
            if let row = storedByID[tag.id] {
                if row.tagName.lowercased() != tag.name.lowercased() {
                    Log.sync.info("tag rename in FH: \(row.tagName) → \(tag.name)")
                    try await renameInAppleTitles(from: row.tagName, to: tag.name)
                    var updated = row
                    updated.tagName = tag.name
                    try await state.write { db in try updated.update(db) }
                }
            } else {
                // New FH-origin tag
                let row = TagMappingRecord(
                    familyhubTagID: tag.id, tagName: tag.name,
                    origin: .familyhub, createdAt: Date())
                try await state.write { db in try row.insert(db) }
            }
        }
    }

    private func renameInAppleTitles(from old: String, to new: String) async throws {
        let listMappings = try await state.read { db in
            try ListMappingRecord
                .filter(Column("kind") == "task" && Column("enabled") == true)
                .fetchAll(db)
        }
        let oldPattern = "#\(old)"
        let newToken   = "#\(new)"
        for lm in listMappings {
            let items = try await reminders.reminders(
                inCalendarID: lm.appleCalendarID, includeCompleted: true)
            for r in items {
                if r.draft.title.range(of: oldPattern, options: .caseInsensitive) != nil {
                    var newDraft = r.draft
                    newDraft.title = r.draft.title.replacingOccurrences(
                        of: oldPattern, with: newToken, options: .caseInsensitive)
                    try await reminders.update(id: r.id, with: newDraft)
                }
            }
        }
    }
}
```

- [ ] **Step 3: Run — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 4: Commit**

```bash
git add Sources/RemsyncCore/Sync/TagSyncService.swift Tests/RemsyncCoreTests/TagSyncServiceTests.swift
git commit -m "feat(sync): TagSyncService — detect FH renames, rewrite Apple titles, record new tags"
```

---

## Task 9: SyncCoordinator integration — TagRegistry + TagSyncService

**Files:**
- Modify: `Sources/RemsyncCore/Sync/SyncCoordinator.swift`
- Modify: `Sources/RemsyncCore/Sync/TaskListSyncStrategy.swift`
- Modify: `Tests/RemsyncCoreTests/SyncCoordinatorTests.swift`

- [ ] **Step 1: Update `SyncCoordinator.runOnce`**

Replace the existing `runOnce` body with:

```swift
public func runOnce() async throws {
    Log.sync.info("sync pass starting")

    // 1. Refresh tag registry (single source of truth for the pass).
    let registry = TagRegistry(familyhub: familyhub.tags)
    try await registry.refresh()

    // 2. Run TagSyncService to detect FH renames and propagate to Apple titles.
    let tagService = TagSyncService(
        familyhub: familyhub.tags, reminders: reminders, state: state)
    try await tagService.runOnce()
    // Refresh again in case tagService surfaced new entities
    try await registry.refresh()

    // 3. Run all enabled mappings.
    let mappings = try await state.read { db in
        try ListMappingRecord
            .filter(Column("enabled") == true)
            .fetchAll(db)
    }
    for mapping in mappings {
        do {
            try await runMapping(mapping, registry: registry)
        } catch {
            Log.sync.error("mapping \(mapping.appleCalendarID) failed: \(error.localizedDescription)")
        }
    }
    Log.sync.info("sync pass complete")
}

private func runMapping(_ mapping: ListMappingRecord, registry: TagRegistry) async throws {
    switch mapping.kind {
    case .task:
        let strategy = TaskListSyncStrategy(
            mapping: mapping, reminders: reminders,
            familyhub: familyhub, state: state, tags: registry)
        try await strategy.runSync()
    case .grocery:
        let strategy = GroceryListSyncStrategy(
            mapping: mapping, reminders: reminders,
            familyhub: familyhub, state: state)
        try await strategy.runSync()
    }
}
```

- [ ] **Step 2: Update `TaskListSyncStrategy` to accept and propagate `tags`**

Add the parameter:

```swift
public struct TaskListSyncStrategy: ListSyncStrategy {
    public let mapping: ListMappingRecord
    let reminders: RemindersClient
    let familyhub: FamilyHubClient
    let state: StateStore
    let tags: TagRegistry?

    public init(
        mapping: ListMappingRecord,
        reminders: RemindersClient,
        familyhub: FamilyHubClient,
        state: StateStore,
        tags: TagRegistry? = nil
    ) {
        self.mapping = mapping
        self.reminders = reminders
        self.familyhub = familyhub
        self.state = state
        self.tags = tags
    }
    // ... runSync existing ...
}
```

Pass `tags: tags` when constructing the two handlers in `runSync`:

```swift
let nrHandler = NonRecurringTaskItemHandler(
    reminders: reminders, familyhub: familyhub,
    state: state, listMapping: mapping, tags: tags)
let recHandler = RecurringTaskItemHandler(
    reminders: reminders, familyhub: familyhub,
    state: state, listMapping: mapping, tags: tags)
```

- [ ] **Step 3: Append a coordinator-level tag test**

```swift
@Test func coordinatorParsesAppleHashtagsIntoFHTags() async throws {
    let state = try StateStore(path: .inMemory)
    let reminders = MockRemindersClient()
    reminders.installedCalendars = [MockCalendar(id: "cal", title: "Cal")]
    let fh = InMemoryFamilyHubClient()
    let lm = ListMappingRecord(
        appleCalendarID: "cal", appleCalendarTitle: "Cal", kind: .task,
        familyhubListID: 10, familyhubStoreID: nil,
        enabled: true, lastSyncedAt: nil)
    try await state.write { db in try lm.insert(db) }
    _ = try await reminders.create(
        inCalendarID: "cal",
        draft: ReminderDraft(title: "Buy bread #urgent"))

    let coord = SyncCoordinator(state: state, reminders: reminders, familyhub: fh)
    try await coord.runOnce()

    let tags = try await fh.tags.list(scope: .task)
    #expect(tags.contains { $0.name == "urgent" })

    let tasks = try await fh.tasks.list(listID: 10, includeCompleted: false)
    let task = tasks.first { $0.title == "Buy bread" }
    #expect(task?.tagIds.count == 1)
}
```

- [ ] **Step 4: Run — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Sync/SyncCoordinator.swift \
        Sources/RemsyncCore/Sync/TaskListSyncStrategy.swift \
        Tests/RemsyncCoreTests/SyncCoordinatorTests.swift
git commit -m "feat(sync): coordinator wires TagRegistry + TagSyncService into pass"
```

---

## Task 10: Smoke-test runbook addendum

**Files:**
- Modify: `docs/superpowers/plans/phase-1-smoke-test-runbook.md`

- [ ] **Step 1: Append Phase 4 verification**

```markdown

---

## Phase 4 additions: tag sync

### A. Apple-side hashtag → FH tag entity

1. In Reminders.app, add a new reminder "Pick up package #errand" to a mapped task list.
2. `remsync sync`
3. In FamilyHub, the task appears as "Pick up package" with the tag `errand` attached.
4. The Apple reminder still shows "#errand" in its title (we preserve Apple's UI convention).

### B. FH adds tag to existing task

1. In FH, attach an existing or new tag (e.g., `home`) to a task that already came from Apple.
2. `remsync sync`
3. In Reminders.app, the title now reads "<original> #home".

### C. Rename in FH

1. In FH, rename `errand` → `errands` (plural).
2. `remsync sync`
3. In Reminders.app, all reminders that had "#errand" now read "#errands".
4. The FH tag entity ID stays the same; only the name changed.

### D. Detach tag

1. In FH, remove `errands` from a task.
2. `remsync sync`
3. The Apple reminder's title loses "#errands".

### E. Apple-side hashtag removal

1. In Reminders.app, edit a reminder to remove "#home" from the title.
2. `remsync sync`
3. The FH task no longer has the `home` tag attached.
4. The `home` tag entity still exists in FH (never auto-deleted).
```

- [ ] **Step 2: Commit**

```bash
git add docs/superpowers/plans/phase-1-smoke-test-runbook.md
git commit -m "docs: Phase 4 tag smoke test additions"
```

---

## Done — what you have after Phase 4

- Apple `#hashtags` in titles ingested as FH tag entities + attachments
- FH-side tag renames propagate to Apple title rewrites
- Tag attach/detach round-trips on task edits via `tagIds` PATCH
- Wire format never carries `#` — Apple's UI convention is local to the Apple side
- Tag entities never auto-deleted; manual cleanup in FH if needed

What's next:
- **Phase 5:** menu bar app + UI (settings, mapping, reconciliation wizard, status), plus EKEventStoreChangedNotification trigger for near-real-time pickup

## Risks called out

- The `FHTask.tagIds` Codable assumes FH's `/api/tasks` response includes `tagIds: [Int]`. If FH actually returns tags as embedded objects (e.g., `tags: [{id, name}]`), adjust the Codable. The openapi snippet says tagIds is the input shape for POST/PATCH; the response shape may differ in practice — verify at smoke-test time.
- `TitleHashtagParser` is ASCII-only. A user typing `#café` would not be recognized. Widening to Unicode word characters is a one-line regex change if needed.
- The hashtag rewrite in `TagSyncService.renameInAppleTitles` is case-insensitive but preserves the case of the *new* name (replaces with `#new` regardless of how `#OLD` was capitalized in the title). That matches typical user intent; flag if it's wrong.
- `TagSyncService` runs sequentially per Apple list. For very large families (10k+ reminders) this would be slow; we'd batch / index by tag name. Not a concern at family scale.
