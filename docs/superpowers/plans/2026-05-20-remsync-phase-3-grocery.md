# remsync Phase 3: Grocery Sync Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Bidirectional sync of grocery items between Apple Reminders lists mapped as `kind: grocery` and FamilyHub's separate grocery item store (which uses stores, not lists, as the routing target).

**Architecture:** New `GroceryItemHandler` and `GroceryListSyncStrategy` parallel to the task ones. New `grocery_mapping` table via a v2 schema migration. Sticky-purchased flag prevents the 4-hour FH undo window from being misread as a deletion.

**Tech Stack:** Same as Phases 1–2.

**Reference:** `docs/superpowers/specs/2026-05-19-remsync-design.md` §6.5.

**Prerequisite:** Phase 2 complete and passing.

---

## Phase 3 Scope

**Included:** `FHGroceryItem`, `FHStore`, `FHRecentPurchase` models; `FHGroceryAPI`, `FHStoreAPI` protocols + HTTP impls; v2 migration adding `grocery_mapping`; `GroceryMappingRecord`; `GroceryItemHandler` with sticky-purchased semantics covering the 4-hour undo window; `GroceryListSyncStrategy`; `SyncCoordinator` updated to route grocery mappings (was skipping in Phase 1); CLI `map-list ... grocery ...` and `stores` commands; smoke-test runbook addendum.

**Deferred:** Tags (Phase 4), UI (Phase 5).

## File Structure Changes

```
Sources/RemsyncCore/
├── Models/
│   ├── FHGroceryItem.swift            — NEW
│   ├── FHStore.swift                   — NEW
│   ├── FHRecentPurchase.swift          — NEW
│   ├── FHGroceryDraft.swift            — NEW
│   └── FHGroceryPatch.swift            — NEW
├── Persistence/
│   ├── Migrations.swift                — MODIFIED: add v2_grocery
│   └── GroceryMappingRecord.swift      — NEW
├── Adapters/
│   ├── FamilyHubClient.swift           — MODIFIED: add grocery, stores
│   └── FamilyHubHTTPClient.swift       — MODIFIED: new sub-APIs
└── Sync/
    ├── GroceryItemHandler.swift         — NEW
    ├── GroceryListSyncStrategy.swift    — NEW
    └── SyncCoordinator.swift            — MODIFIED: route grocery mappings
```

---

## Task 1: FamilyHub grocery + store models

**Files:**
- Create: `Sources/RemsyncCore/Models/FHGroceryItem.swift`
- Create: `Sources/RemsyncCore/Models/FHStore.swift`
- Create: `Sources/RemsyncCore/Models/FHRecentPurchase.swift`
- Create: `Sources/RemsyncCore/Models/FHGroceryDraft.swift`
- Create: `Sources/RemsyncCore/Models/FHGroceryPatch.swift`
- Modify: `Tests/RemsyncCoreTests/ModelDecodingTests.swift`

- [ ] **Step 1: Append tests**

```swift
@Test func decodesGroceryItem() throws {
    let json = """
    {"id":42,"name":"Milk","amount":2,"storeId":7,
     "lastPurchasedAt":null,"addedById":null,
     "createdAt":"2026-05-19T00:00:00Z"}
    """.data(using: .utf8)!
    let decoder = JSONDecoder(); decoder.dateDecodingStrategy = .iso8601
    let g = try decoder.decode(FHGroceryItem.self, from: json)
    #expect(g.name == "Milk")
    #expect(g.amount == 2)
    #expect(g.storeId == 7)
}

@Test func decodesStore() throws {
    let json = """
    {"id":7,"name":"Trader Joe's","emoji":"🌮",
     "color":"red","displayOrder":1,"createdAt":"2026-05-19T00:00:00Z"}
    """.data(using: .utf8)!
    let s = try JSONDecoder.iso8601.decode(FHStore.self, from: json)
    #expect(s.name == "Trader Joe's")
}

extension JSONDecoder {
    static var iso8601: JSONDecoder {
        let d = JSONDecoder(); d.dateDecodingStrategy = .iso8601; return d
    }
}
```

- [ ] **Step 2: Implement `FHGroceryItem.swift`**

```swift
import Foundation

public struct FHGroceryItem: Codable, Equatable, Sendable {
    public let id: Int
    public let name: String
    public let amount: Int
    public let storeId: Int?
    public let lastPurchasedAt: Date?
    public let addedById: Int?
    public let createdAt: Date

    public init(id: Int, name: String, amount: Int, storeId: Int?,
                lastPurchasedAt: Date?, addedById: Int?, createdAt: Date) {
        self.id = id; self.name = name; self.amount = amount
        self.storeId = storeId; self.lastPurchasedAt = lastPurchasedAt
        self.addedById = addedById; self.createdAt = createdAt
    }
}
```

- [ ] **Step 3: Implement `FHStore.swift`**

```swift
import Foundation

public struct FHStore: Codable, Equatable, Sendable {
    public let id: Int
    public let name: String
    public let emoji: String
    public let color: String
    public let displayOrder: Int
    public let createdAt: Date

    public init(id: Int, name: String, emoji: String, color: String,
                displayOrder: Int, createdAt: Date) {
        self.id = id; self.name = name; self.emoji = emoji
        self.color = color; self.displayOrder = displayOrder
        self.createdAt = createdAt
    }
}
```

- [ ] **Step 4: Implement `FHRecentPurchase.swift`**

```swift
import Foundation

public struct FHRecentPurchase: Codable, Equatable, Sendable {
    public let id: Int
    public let groceryItemId: Int?
    public let nameSnapshot: String
    public let storeId: Int?
    public let amount: Int
    public let purchasedAt: Date
    public let undoable: Bool

    public init(id: Int, groceryItemId: Int?, nameSnapshot: String,
                storeId: Int?, amount: Int, purchasedAt: Date, undoable: Bool) {
        self.id = id; self.groceryItemId = groceryItemId
        self.nameSnapshot = nameSnapshot; self.storeId = storeId
        self.amount = amount; self.purchasedAt = purchasedAt
        self.undoable = undoable
    }
}
```

- [ ] **Step 5: Implement `FHGroceryDraft.swift`**

```swift
import Foundation

public struct FHGroceryDraft: Codable, Equatable, Sendable {
    public let name: String
    public let amount: Int
    public let storeId: Int?
    public let addedById: Int?

    public init(name: String, amount: Int = 1,
                storeId: Int? = nil, addedById: Int? = nil) {
        self.name = name; self.amount = amount
        self.storeId = storeId; self.addedById = addedById
    }
}
```

- [ ] **Step 6: Implement `FHGroceryPatch.swift`**

```swift
import Foundation

public struct FHGroceryPatch: Encodable, Equatable, Sendable {
    public var name: String?
    public var amount: Int?
    public var storeId: OptionalProperty<Int>?
    public var purchased: Bool?

    public init() {}

    public func encode(to encoder: Encoder) throws {
        var c = encoder.container(keyedBy: CodingKeys.self)
        if let v = name { try c.encode(v, forKey: .name) }
        if let v = amount { try c.encode(v, forKey: .amount) }
        if let v = storeId {
            switch v {
            case .value(let id): try c.encode(id, forKey: .storeId)
            case .null: try c.encodeNil(forKey: .storeId)
            }
        }
        if let v = purchased { try c.encode(v, forKey: .purchased) }
    }

    enum CodingKeys: String, CodingKey {
        case name, amount, storeId, purchased
    }
}
```

- [ ] **Step 7: Run — expect pass**

Run: `swift test`
Expected: New model decoding tests pass.

- [ ] **Step 8: Commit**

```bash
git add Sources/RemsyncCore/Models/FHGroceryItem.swift \
        Sources/RemsyncCore/Models/FHStore.swift \
        Sources/RemsyncCore/Models/FHRecentPurchase.swift \
        Sources/RemsyncCore/Models/FHGroceryDraft.swift \
        Sources/RemsyncCore/Models/FHGroceryPatch.swift \
        Tests/RemsyncCoreTests/ModelDecodingTests.swift
git commit -m "feat(models): FHGroceryItem, FHStore, FHRecentPurchase, FHGroceryDraft/Patch"
```

---

## Task 2: FHGroceryAPI + FHStoreAPI protocols and HTTP impls

**Files:**
- Modify: `Sources/RemsyncCore/Adapters/FamilyHubClient.swift`
- Modify: `Sources/RemsyncCore/Adapters/FamilyHubHTTPClient.swift`

- [ ] **Step 1: Add protocols to `FamilyHubClient.swift`**

Append:

```swift
public protocol FHGroceryAPI: Sendable {
    func list(storeId: Int?, includePurchased: Bool) async throws -> [FHGroceryItem]
    func create(_ draft: FHGroceryDraft) async throws -> FHGroceryItem
    func update(id: Int, patch: FHGroceryPatch) async throws -> FHGroceryItem
    func delete(id: Int) async throws
    func recent(days: Int) async throws -> [FHRecentPurchase]
}

public protocol FHStoreAPI: Sendable {
    func list() async throws -> [FHStore]
}
```

Update `FamilyHubClient` to include them:

```swift
public protocol FamilyHubClient: Sendable {
    var tasks: FHTaskAPI { get }
    var lists: FHListAPI { get }
    var grocery: FHGroceryAPI { get }
    var stores: FHStoreAPI { get }
}
```

- [ ] **Step 2: Implement HTTP impls in `FamilyHubHTTPClient.swift`**

Inside `FamilyHubHTTPClient.init`, after the existing `self.tasks` and `self.lists`, set:

```swift
self.grocery = GroceryAPIImpl(core: core)
self.stores = StoreAPIImpl(core: core)
```

Add the properties:

```swift
public let grocery: FHGroceryAPI
public let stores: FHStoreAPI
```

Append the impls below the existing `TaskAPIImpl`:

```swift
final class GroceryAPIImpl: FHGroceryAPI {
    private let core: HTTPCore
    init(core: HTTPCore) { self.core = core }

    func list(storeId: Int?, includePurchased: Bool) async throws -> [FHGroceryItem] {
        var q: [URLQueryItem] = [.init(name: "includePurchased",
                                       value: includePurchased ? "true" : "false")]
        if let id = storeId { q.append(.init(name: "storeId", value: String(id))) }
        return try await core.request(method: "GET", path: "/api/grocery",
                                       query: q, body: Optional<NoBody>.none)
    }

    func create(_ draft: FHGroceryDraft) async throws -> FHGroceryItem {
        try await core.request(method: "POST", path: "/api/grocery", body: draft)
    }

    func update(id: Int, patch: FHGroceryPatch) async throws -> FHGroceryItem {
        try await core.request(method: "PATCH", path: "/api/grocery/\(id)", body: patch)
    }

    func delete(id: Int) async throws {
        try await core.requestVoid(method: "DELETE", path: "/api/grocery/\(id)",
                                     body: Optional<NoBody>.none)
    }

    func recent(days: Int) async throws -> [FHRecentPurchase] {
        try await core.request(method: "GET", path: "/api/grocery/recent",
                                query: [.init(name: "days", value: String(days))],
                                body: Optional<NoBody>.none)
    }
}

final class StoreAPIImpl: FHStoreAPI {
    private let core: HTTPCore
    init(core: HTTPCore) { self.core = core }

    func list() async throws -> [FHStore] {
        try await core.request(method: "GET", path: "/api/stores", body: Optional<NoBody>.none)
    }
}
```

- [ ] **Step 3: Update test infrastructure**

The Phase 1 test `InMemoryFamilyHubClient` needs grocery and stores added to satisfy the protocol. In `NonRecurringHandlerTests.swift`, find `InMemoryFamilyHubClient` and update:

```swift
final class InMemoryFamilyHubClient: FamilyHubClient, @unchecked Sendable {
    let tasks: FHTaskAPI
    let lists: FHListAPI
    let grocery: FHGroceryAPI
    let stores: FHStoreAPI
    let groceryStorage = GroceryStorage()
    let storeStorage = StoreStorage()

    init() {
        let store = TaskStorage()
        tasks = InMemoryTaskAPI(storage: store)
        lists = InMemoryListAPI()
        grocery = InMemoryGroceryAPI(storage: groceryStorage)
        stores = InMemoryStoreAPI(storage: storeStorage)
    }
}

actor GroceryStorage {
    var items: [Int: FHGroceryItem] = [:]
    var nextID = 1
    func nextIDIncrement() -> Int { defer { nextID += 1 }; return nextID }
    func put(_ item: FHGroceryItem) { items[item.id] = item }
    func remove(_ id: Int) { items.removeValue(forKey: id) }
}

actor StoreStorage {
    var stores: [Int: FHStore] = [
        1: FHStore(id: 1, name: "Default Store", emoji: "🛒",
                   color: "blue", displayOrder: 1, createdAt: Date())
    ]
    func all() -> [FHStore] { stores.values.sorted { $0.displayOrder < $1.displayOrder } }
}

final class InMemoryGroceryAPI: FHGroceryAPI, @unchecked Sendable {
    let storage: GroceryStorage
    init(storage: GroceryStorage) { self.storage = storage }

    func list(storeId: Int?, includePurchased: Bool) async throws -> [FHGroceryItem] {
        await storage.items.values
            .filter { (storeId == nil || $0.storeId == storeId) }
            .filter { includePurchased || ($0.lastPurchasedAt == nil) }
            .sorted { $0.id < $1.id }
    }
    func create(_ draft: FHGroceryDraft) async throws -> FHGroceryItem {
        let id = await storage.nextIDIncrement()
        let item = FHGroceryItem(id: id, name: draft.name, amount: draft.amount,
                                  storeId: draft.storeId, lastPurchasedAt: nil,
                                  addedById: draft.addedById, createdAt: Date())
        await storage.put(item)
        return item
    }
    func update(id: Int, patch: FHGroceryPatch) async throws -> FHGroceryItem {
        var item = await storage.items[id]!
        if let n = patch.name {
            item = FHGroceryItem(id: item.id, name: n, amount: item.amount,
                                  storeId: item.storeId,
                                  lastPurchasedAt: item.lastPurchasedAt,
                                  addedById: item.addedById, createdAt: item.createdAt)
        }
        if let a = patch.amount {
            item = FHGroceryItem(id: item.id, name: item.name, amount: a,
                                  storeId: item.storeId,
                                  lastPurchasedAt: item.lastPurchasedAt,
                                  addedById: item.addedById, createdAt: item.createdAt)
        }
        if let p = patch.purchased {
            item = FHGroceryItem(id: item.id, name: item.name, amount: item.amount,
                                  storeId: item.storeId,
                                  lastPurchasedAt: p ? Date() : nil,
                                  addedById: item.addedById, createdAt: item.createdAt)
        }
        await storage.put(item)
        return item
    }
    func delete(id: Int) async throws { await storage.remove(id) }
    func recent(days: Int) async throws -> [FHRecentPurchase] { [] }
}

final class InMemoryStoreAPI: FHStoreAPI, @unchecked Sendable {
    let storage: StoreStorage
    init(storage: StoreStorage) { self.storage = storage }
    func list() async throws -> [FHStore] { await storage.all() }
}
```

- [ ] **Step 4: Build — verify everything compiles**

Run: `swift build`
Expected: Compiles.

Run: `swift test`
Expected: Existing tests still pass.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Adapters/FamilyHubClient.swift \
        Sources/RemsyncCore/Adapters/FamilyHubHTTPClient.swift \
        Tests/RemsyncCoreTests/NonRecurringHandlerTests.swift
git commit -m "feat(adapters): FHGroceryAPI + FHStoreAPI protocols and HTTP impls"
```

---

## Task 3: v2 schema migration — grocery_mapping

**Files:**
- Modify: `Sources/RemsyncCore/Persistence/Migrations.swift`
- Modify: `Tests/RemsyncCoreTests/PersistenceTests.swift`

- [ ] **Step 1: Write the test**

```swift
@Test func v2MigrationAddsGroceryMapping() async throws {
    let store = try StateStore(path: .inMemory)
    let exists = try await store.read { db in
        try db.tableExists("grocery_mapping")
    }
    #expect(exists)
}
```

- [ ] **Step 2: Run — expect failure**

Run: `swift test`
Expected: `grocery_mapping` table not found.

- [ ] **Step 3: Add the v2 migration**

In `Migrations.swift`, append to `register(in:)`:

```swift
migrator.registerMigration("v2_grocery_mapping") { db in
    try db.create(table: "grocery_mapping") { t in
        t.primaryKey("apple_reminder_id", .text)
        t.column("familyhub_grocery_id", .integer).notNull().unique()
        t.column("apple_calendar_id", .text)
            .notNull()
            .references("list_mapping", onDelete: .cascade)
        t.column("apple_snapshot_hash", .text).notNull()
        t.column("familyhub_snapshot_hash", .text).notNull()
        t.column("name_hash", .text)
        t.column("purchased_hash", .text)
        t.column("is_purchased_sticky", .integer).notNull().defaults(to: 0)
        t.column("last_synced_at", .text).notNull()
    }
}
```

- [ ] **Step 4: Run — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Persistence/Migrations.swift Tests/RemsyncCoreTests/PersistenceTests.swift
git commit -m "feat(persistence): v2 migration adds grocery_mapping table"
```

---

## Task 4: GroceryMappingRecord

**Files:**
- Create: `Sources/RemsyncCore/Persistence/GroceryMappingRecord.swift`
- Modify: `Tests/RemsyncCoreTests/PersistenceTests.swift`

- [ ] **Step 1: Write the test**

```swift
@Test func canCRUDGroceryMappingRecord() async throws {
    let store = try StateStore(path: .inMemory)
    let listRow = ListMappingRecord(
        appleCalendarID: "grocal", appleCalendarTitle: "Costco",
        kind: .grocery, familyhubListID: nil, familyhubStoreID: 5,
        enabled: true, lastSyncedAt: nil)
    try await store.write { db in try listRow.insert(db) }
    let row = GroceryMappingRecord(
        appleReminderID: "r1", familyhubGroceryID: 100,
        appleCalendarID: "grocal",
        appleSnapshotHash: "a", familyhubSnapshotHash: "f",
        nameHash: "n", purchasedHash: "p",
        isPurchasedSticky: false, lastSyncedAt: Date())
    try await store.write { db in try row.insert(db) }
    let fetched = try await store.read { db in
        try GroceryMappingRecord.fetchOne(db, key: "r1")
    }
    #expect(fetched?.familyhubGroceryID == 100)
    #expect(fetched?.isPurchasedSticky == false)
}
```

- [ ] **Step 2: Implement `GroceryMappingRecord.swift`**

```swift
import Foundation
import GRDB

public struct GroceryMappingRecord: Codable, FetchableRecord, PersistableRecord, Equatable {
    public var appleReminderID: String
    public var familyhubGroceryID: Int
    public var appleCalendarID: String
    public var appleSnapshotHash: String
    public var familyhubSnapshotHash: String
    public var nameHash: String?
    public var purchasedHash: String?
    public var isPurchasedSticky: Bool
    public var lastSyncedAt: Date

    public static let databaseTableName = "grocery_mapping"

    enum CodingKeys: String, CodingKey {
        case appleReminderID = "apple_reminder_id"
        case familyhubGroceryID = "familyhub_grocery_id"
        case appleCalendarID = "apple_calendar_id"
        case appleSnapshotHash = "apple_snapshot_hash"
        case familyhubSnapshotHash = "familyhub_snapshot_hash"
        case nameHash = "name_hash"
        case purchasedHash = "purchased_hash"
        case isPurchasedSticky = "is_purchased_sticky"
        case lastSyncedAt = "last_synced_at"
    }

    public init(
        appleReminderID: String, familyhubGroceryID: Int,
        appleCalendarID: String,
        appleSnapshotHash: String, familyhubSnapshotHash: String,
        nameHash: String?, purchasedHash: String?,
        isPurchasedSticky: Bool, lastSyncedAt: Date
    ) {
        self.appleReminderID = appleReminderID
        self.familyhubGroceryID = familyhubGroceryID
        self.appleCalendarID = appleCalendarID
        self.appleSnapshotHash = appleSnapshotHash
        self.familyhubSnapshotHash = familyhubSnapshotHash
        self.nameHash = nameHash
        self.purchasedHash = purchasedHash
        self.isPurchasedSticky = isPurchasedSticky
        self.lastSyncedAt = lastSyncedAt
    }
}
```

- [ ] **Step 3: Run — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 4: Commit**

```bash
git add Sources/RemsyncCore/Persistence/GroceryMappingRecord.swift Tests/RemsyncCoreTests/PersistenceTests.swift
git commit -m "feat(persistence): GroceryMappingRecord with CRUD"
```

---

## Task 5: GroceryItemHandler — new on either side

**Files:**
- Create: `Sources/RemsyncCore/Sync/GroceryItemHandler.swift`
- Create: `Tests/RemsyncCoreTests/GroceryHandlerTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
import Foundation
@testable import RemsyncCore

@Test func newOnApple_createsFHGroceryItemWithMappedStore() async throws {
    let env = GroceryEnv()
    let listMapping = try await env.installGroceryMapping(
        appleCalID: "g", fhStoreID: 5)
    let appleID = try await env.reminders.create(
        inCalendarID: "g", draft: ReminderDraft(title: "Milk"))
    let apple = try await env.reminders.reminder(id: appleID)

    let handler = GroceryItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: listMapping)
    try await handler.reconcile(apple: apple, familyhub: nil, mapping: nil)

    let fh = try await env.familyhub.grocery.list(storeId: 5, includePurchased: false)
    #expect(fh.contains { $0.name == "Milk" && $0.amount == 1 })
}

@Test func newOnFH_createsAppleReminder() async throws {
    let env = GroceryEnv()
    let listMapping = try await env.installGroceryMapping(
        appleCalID: "g", fhStoreID: 5)
    let fhItem = try await env.familyhub.grocery.create(
        FHGroceryDraft(name: "Bread", amount: 2, storeId: 5))
    let handler = GroceryItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: listMapping)
    try await handler.reconcile(apple: nil, familyhub: fhItem, mapping: nil)

    let appleAll = try await env.reminders.reminders(inCalendarID: "g", includeCompleted: false)
    #expect(appleAll.contains { $0.draft.title == "Bread" })
}

actor GroceryEnv {
    let state: StateStore
    let reminders = MockRemindersClient()
    let familyhub = InMemoryFamilyHubClient()

    init() throws {
        self.state = try StateStore(path: .inMemory)
        self.reminders.installedCalendars = [MockCalendar(id: "g", title: "Groceries")]
    }

    func installGroceryMapping(appleCalID: String, fhStoreID: Int?) async throws -> ListMappingRecord {
        let row = ListMappingRecord(
            appleCalendarID: appleCalID, appleCalendarTitle: "G",
            kind: .grocery, familyhubListID: nil, familyhubStoreID: fhStoreID,
            enabled: true, lastSyncedAt: nil)
        try await state.write { db in try row.insert(db) }
        return row
    }
}
```

- [ ] **Step 2: Implement `GroceryItemHandler.swift` — skeleton + new-side cases**

```swift
import Foundation
import GRDB

public struct GroceryItemHandler: ItemHandler {
    public typealias FHItem = FHGroceryItem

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
        apple: Reminder?, familyhub fhItem: FHGroceryItem?, mapping: TaskMappingRecord?
    ) async throws {
        // GroceryItemHandler doesn't use TaskMappingRecord; it has its own row type.
        // We accept TaskMappingRecord here only to satisfy the protocol's associated
        // type from Phase 1. The strategy passes nil here and looks up the grocery
        // mapping via the StateStore separately.
        let groceryMapping = try await loadGroceryMapping(for: apple, or: fhItem)
        let identity = IdentityCase.classify(
            appleExists: apple != nil,
            familyhubExists: fhItem != nil,
            mappingExists: groceryMapping != nil
        )
        switch identity {
        case .newOnApple:
            try await handleNewOnApple(apple!)
        case .newOnFamilyhub:
            try await handleNewOnFamilyhub(fhItem!)
        case .bothNoMapping:
            Log.sync.warning("grocery: both sides exist without mapping; surfacing to user")
        case .normalSync:
            try await handleNormalSync(apple: apple!, fhItem: fhItem!, mapping: groceryMapping!)
        case .familyhubDeleted:
            try await handleFHDeleted(apple: apple!, mapping: groceryMapping!)
        case .appleDeleted:
            try await handleAppleDeleted(fhItem: fhItem!, mapping: groceryMapping!)
        case .bothDeleted:
            try await dropMapping(groceryMapping!.appleReminderID)
        case .ghost:
            Log.sync.error("grocery: ghost classification")
        }
    }

    // MARK: - Helpers

    private func loadGroceryMapping(for apple: Reminder?, or fh: FHGroceryItem?) async throws -> GroceryMappingRecord? {
        if let apple = apple {
            if let row = try await state.read({ db in
                try GroceryMappingRecord.fetchOne(db, key: apple.id)
            }) { return row }
        }
        if let fh = fh {
            return try await state.read { db in
                try GroceryMappingRecord
                    .filter(Column("familyhub_grocery_id") == fh.id)
                    .fetchOne(db)
            }
        }
        return nil
    }

    private func dropMapping(_ id: String) async throws {
        try await state.write { db in
            _ = try GroceryMappingRecord.deleteOne(db, key: id)
        }
    }

    // MARK: - Cases (this task)

    private func handleNewOnApple(_ apple: Reminder) async throws {
        let draft = FHGroceryDraft(
            name: apple.draft.title,
            amount: 1,                       // default per spec; user adjusts in FH
            storeId: listMapping.familyhubStoreID,
            addedById: nil
        )
        let created = try await familyhub.grocery.create(draft)
        try await recordMapping(apple: apple, fhItem: created)
        // If the Apple reminder was created already-completed (rare edge case),
        // immediately mark it purchased in FH.
        if apple.draft.isCompleted {
            var patch = FHGroceryPatch()
            patch.purchased = true
            let updated = try await familyhub.grocery.update(id: created.id, patch: patch)
            try await recordMapping(apple: apple, fhItem: updated, sticky: true)
        }
    }

    private func handleNewOnFamilyhub(_ fhItem: FHGroceryItem) async throws {
        let draft = ReminderDraft(
            title: fhItem.name,
            isCompleted: fhItem.lastPurchasedAt != nil,
            completionDate: fhItem.lastPurchasedAt
        )
        let id = try await reminders.create(inCalendarID: listMapping.appleCalendarID, draft: draft)
        guard let apple = try await reminders.reminder(id: id) else {
            throw RemsyncError.eventKitFailure(reason: "just-created reminder \(id) not retrievable")
        }
        try await recordMapping(apple: apple, fhItem: fhItem,
                                 sticky: fhItem.lastPurchasedAt != nil)
    }

    private func recordMapping(apple: Reminder, fhItem: FHGroceryItem, sticky: Bool = false) async throws {
        let nameHash = SnapshotHasher.hash(["v": apple.draft.title])
        let purchasedHash = SnapshotHasher.hash([
            "v": SnapshotHasher.encode(fhItem.lastPurchasedAt != nil)
        ])
        let appleHash = SnapshotHasher.hash([
            "name": nameHash,
            "purchased": SnapshotHasher.encode(apple.draft.isCompleted)
        ])
        let fhHash = SnapshotHasher.hash([
            "name": SnapshotHasher.hash(["v": fhItem.name]),
            "purchased": purchasedHash
        ])
        let row = GroceryMappingRecord(
            appleReminderID: apple.id,
            familyhubGroceryID: fhItem.id,
            appleCalendarID: listMapping.appleCalendarID,
            appleSnapshotHash: appleHash,
            familyhubSnapshotHash: fhHash,
            nameHash: nameHash,
            purchasedHash: purchasedHash,
            isPurchasedSticky: sticky,
            lastSyncedAt: Date()
        )
        try await state.write { db in
            // Upsert
            _ = try GroceryMappingRecord.deleteOne(db, key: apple.id)
            try row.insert(db)
        }
    }

    // MARK: - Other cases (filled in next task)

    private func handleNormalSync(apple: Reminder, fhItem: FHGroceryItem, mapping: GroceryMappingRecord) async throws {
        Log.sync.debug("grocery normalSync stub for item \(fhItem.id)")
    }
    private func handleFHDeleted(apple: Reminder, mapping: GroceryMappingRecord) async throws {
        // Sticky check: if we already saw this item purchased, treat the disappearance
        // from /api/grocery as "aged out", not deleted. Don't remove the Apple reminder.
        if mapping.isPurchasedSticky {
            Log.sync.debug("grocery item \(mapping.familyhubGroceryID) aged out of FH undo window — keeping Apple side")
            return
        }
        try await reminders.delete(id: apple.id)
        try await dropMapping(mapping.appleReminderID)
    }
    private func handleAppleDeleted(fhItem: FHGroceryItem, mapping: GroceryMappingRecord) async throws {
        try await familyhub.grocery.delete(id: fhItem.id)
        try await dropMapping(mapping.appleReminderID)
    }
}
```

- [ ] **Step 3: Run — expect pass**

Run: `swift test`
Expected: New + existing tests pass.

- [ ] **Step 4: Commit**

```bash
git add Sources/RemsyncCore/Sync/GroceryItemHandler.swift Tests/RemsyncCoreTests/GroceryHandlerTests.swift
git commit -m "feat(sync): GroceryItemHandler skeleton + new-side + delete cases"
```

---

## Task 6: GroceryItemHandler — normalSync + sticky purchased semantics

**Files:**
- Modify: `Sources/RemsyncCore/Sync/GroceryItemHandler.swift`
- Modify: `Tests/RemsyncCoreTests/GroceryHandlerTests.swift`

- [ ] **Step 1: Write the test**

```swift
@Test func applePurchase_setsLastPurchasedAtAndMarksSticky() async throws {
    let env = GroceryEnv()
    let mapping = try await env.installGroceryMapping(appleCalID: "g", fhStoreID: 5)
    let appleID = try await env.reminders.create(
        inCalendarID: "g", draft: ReminderDraft(title: "Eggs"))
    let handler = GroceryItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: mapping)
    let apple = try await env.reminders.reminder(id: appleID)
    try await handler.reconcile(apple: apple, familyhub: nil, mapping: nil)

    // Now complete on Apple
    try await env.reminders.setCompleted(id: appleID, completed: true, date: Date())
    let appleNow = try await env.reminders.reminder(id: appleID)
    let fhItem = try await env.familyhub.grocery.list(storeId: 5, includePurchased: true)
                          .first { $0.name == "Eggs" }!
    try await handler.reconcile(apple: appleNow, familyhub: fhItem, mapping: nil)

    let updated = try await env.familyhub.grocery.list(storeId: 5, includePurchased: true)
                          .first { $0.name == "Eggs" }!
    #expect(updated.lastPurchasedAt != nil)

    let groceryMapping = try await env.state.read { db in
        try GroceryMappingRecord.fetchOne(db, key: appleID)
    }
    #expect(groceryMapping?.isPurchasedSticky == true)
}

@Test func stickyPreventsTreatingDisappearanceAsDelete() async throws {
    let env = GroceryEnv()
    let mapping = try await env.installGroceryMapping(appleCalID: "g", fhStoreID: 5)
    // Pre-create + sticky mapping
    let appleID = try await env.reminders.create(
        inCalendarID: "g", draft: ReminderDraft(title: "Flour",
                                                 isCompleted: true,
                                                 completionDate: Date()))
    let item = try await env.familyhub.grocery.create(
        FHGroceryDraft(name: "Flour", amount: 1, storeId: 5))
    var patch = FHGroceryPatch(); patch.purchased = true
    _ = try await env.familyhub.grocery.update(id: item.id, patch: patch)

    let apple = try await env.reminders.reminder(id: appleID)
    let handler = GroceryItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: mapping)
    // First pass establishes sticky mapping
    try await handler.reconcile(apple: apple, familyhub:
        try await env.familyhub.grocery.list(storeId: 5, includePurchased: true).first!,
        mapping: nil)

    // Simulate FH ageing out: delete from grocery (moved to history)
    try await env.familyhub.grocery.delete(id: item.id)

    // Second pass: FH no longer returns the item. Sticky must prevent Apple deletion.
    let groceryMappingBefore = try await env.state.read { db in
        try GroceryMappingRecord.fetchOne(db, key: appleID)
    }
    #expect(groceryMappingBefore?.isPurchasedSticky == true)

    try await handler.reconcile(apple: apple, familyhub: nil, mapping: nil)

    // Apple reminder must still exist
    let appleStill = try await env.reminders.reminder(id: appleID)
    #expect(appleStill != nil)

    // Mapping row must still exist (sticky)
    let mappingStill = try await env.state.read { db in
        try GroceryMappingRecord.fetchOne(db, key: appleID)
    }
    #expect(mappingStill != nil)
}
```

- [ ] **Step 2: Implement `handleNormalSync` + supporting clear logic**

Replace the stub `handleNormalSync` with:

```swift
private func handleNormalSync(
    apple: Reminder, fhItem: FHGroceryItem, mapping: GroceryMappingRecord
) async throws {
    let currentAppleNameHash = SnapshotHasher.hash(["v": apple.draft.title])
    let currentFHNameHash = SnapshotHasher.hash(["v": fhItem.name])
    let appleCompleted = apple.draft.isCompleted
    let fhPurchased = fhItem.lastPurchasedAt != nil
    let currentApplePurchasedHash = SnapshotHasher.hash([
        "v": SnapshotHasher.encode(appleCompleted)])
    let currentFHPurchasedHash = SnapshotHasher.hash([
        "v": SnapshotHasher.encode(fhPurchased)])

    let nameChangedApple = currentAppleNameHash != (mapping.nameHash ?? "")
    let nameChangedFH    = currentFHNameHash    != (mapping.nameHash ?? "")
    let purchasedChangedApple = currentApplePurchasedHash != (mapping.purchasedHash ?? "")
    let purchasedChangedFH    = currentFHPurchasedHash    != (mapping.purchasedHash ?? "")

    // Name reconciliation (FH wins on conflict)
    let nameResolution = ConflictResolver.resolve(
        appleValue: apple.draft.title, appleChanged: nameChangedApple,
        familyhubValue: fhItem.name, familyhubChanged: nameChangedFH)
    var newAppleDraft = apple.draft
    var groceryPatch = FHGroceryPatch()
    switch nameResolution {
    case .noChange: break
    case .applyToApple(let v): newAppleDraft.title = v
    case .applyToFamilyhub(let v): groceryPatch.name = v
    }

    // Purchased reconciliation
    let purchaseRes = ConflictResolver.resolve(
        appleValue: appleCompleted, appleChanged: purchasedChangedApple,
        familyhubValue: fhPurchased, familyhubChanged: purchasedChangedFH)
    var becameSticky = mapping.isPurchasedSticky
    switch purchaseRes {
    case .noChange: break
    case .applyToApple(let purchased):
        newAppleDraft.isCompleted = purchased
        newAppleDraft.completionDate = purchased ? Date() : nil
        if purchased { becameSticky = true }
    case .applyToFamilyhub(let purchased):
        groceryPatch.purchased = purchased
        if purchased { becameSticky = true }
    }

    // Apply Apple-side
    if newAppleDraft != apple.draft {
        try await reminders.update(id: apple.id, with: newAppleDraft)
    }

    // Apply FH-side
    var updatedFH = fhItem
    if groceryPatch != FHGroceryPatch() {
        updatedFH = try await familyhub.grocery.update(id: fhItem.id, patch: groceryPatch)
        if updatedFH.lastPurchasedAt != nil { becameSticky = true }
    }

    // Re-record mapping with possibly-flipped sticky bit
    let nameHash = SnapshotHasher.hash(["v": updatedFH.name])
    let purchasedHash = SnapshotHasher.hash([
        "v": SnapshotHasher.encode(updatedFH.lastPurchasedAt != nil)])
    var updated = mapping
    updated.nameHash = nameHash
    updated.purchasedHash = purchasedHash
    updated.appleSnapshotHash = SnapshotHasher.hash([
        "name": nameHash,
        "purchased": SnapshotHasher.encode(newAppleDraft.isCompleted)])
    updated.familyhubSnapshotHash = SnapshotHasher.hash([
        "name": nameHash, "purchased": purchasedHash])
    updated.isPurchasedSticky = becameSticky
    updated.lastSyncedAt = Date()
    try await state.write { db in try updated.update(db) }
}
```

Also update `handleNewOnApple` to set sticky if the new item already purchased — it already does. Verify that path persists sticky correctly (the current code re-records mapping; ensure the second `recordMapping` call with `sticky: true` is reached when needed).

- [ ] **Step 3: Run — expect pass**

Run: `swift test`
Expected: Both new tests pass alongside existing.

- [ ] **Step 4: Commit**

```bash
git add Sources/RemsyncCore/Sync/GroceryItemHandler.swift Tests/RemsyncCoreTests/GroceryHandlerTests.swift
git commit -m "feat(sync): grocery normalSync + sticky purchased semantics"
```

---

## Task 7: GroceryListSyncStrategy

**Files:**
- Create: `Sources/RemsyncCore/Sync/GroceryListSyncStrategy.swift`
- Create: `Tests/RemsyncCoreTests/GroceryListStrategyTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
import Foundation
@testable import RemsyncCore

@Test func groceryStrategyEnumeratesBothSides() async throws {
    let env = GroceryEnv()
    let mapping = try await env.installGroceryMapping(appleCalID: "g", fhStoreID: 5)
    _ = try await env.reminders.create(inCalendarID: "g",
                                         draft: ReminderDraft(title: "Apple-only"))
    _ = try await env.familyhub.grocery.create(
        FHGroceryDraft(name: "FH-only", amount: 1, storeId: 5))

    let strategy = GroceryListSyncStrategy(
        mapping: mapping, reminders: env.reminders,
        familyhub: env.familyhub, state: env.state)
    try await strategy.runSync()

    let appleAll = try await env.reminders.reminders(inCalendarID: "g", includeCompleted: true)
    let fhAll = try await env.familyhub.grocery.list(storeId: 5, includePurchased: true)
    #expect(appleAll.contains { $0.draft.title == "FH-only" })
    #expect(fhAll.contains { $0.name == "Apple-only" })
}

@Test func groceryStrategySurvivesStickyAcrossPasses() async throws {
    let env = GroceryEnv()
    let mapping = try await env.installGroceryMapping(appleCalID: "g", fhStoreID: 5)
    _ = try await env.reminders.create(inCalendarID: "g",
                                         draft: ReminderDraft(title: "Salt"))

    let strategy = GroceryListSyncStrategy(
        mapping: mapping, reminders: env.reminders,
        familyhub: env.familyhub, state: env.state)
    try await strategy.runSync()
    let appleID = try await env.reminders.reminders(inCalendarID: "g", includeCompleted: false).first!.id

    // Mark purchased via Apple-side completion
    try await env.reminders.setCompleted(id: appleID, completed: true, date: Date())
    try await strategy.runSync()

    // Now have FH remove the item (simulating aging out)
    let fhBefore = try await env.familyhub.grocery.list(storeId: 5, includePurchased: true)
    for it in fhBefore where it.name == "Salt" {
        try await env.familyhub.grocery.delete(id: it.id)
    }
    try await strategy.runSync()

    // Apple reminder must still exist (sticky honored)
    let still = try await env.reminders.reminder(id: appleID)
    #expect(still != nil)
    #expect(still?.draft.isCompleted == true)
}
```

- [ ] **Step 2: Implement `GroceryListSyncStrategy.swift`**

```swift
import Foundation
import GRDB

public struct GroceryListSyncStrategy: ListSyncStrategy {
    public let mapping: ListMappingRecord
    let reminders: RemindersClient
    let familyhub: FamilyHubClient
    let state: StateStore

    public init(
        mapping: ListMappingRecord,
        reminders: RemindersClient,
        familyhub: FamilyHubClient,
        state: StateStore
    ) {
        self.mapping = mapping
        self.reminders = reminders
        self.familyhub = familyhub
        self.state = state
    }

    public func runSync() async throws {
        guard mapping.kind == .grocery else {
            throw RemsyncError.persistenceFailure(reason: "grocery strategy on non-grocery mapping")
        }

        async let appleAsync = reminders.reminders(
            inCalendarID: mapping.appleCalendarID, includeCompleted: true)
        async let fhAsync = familyhub.grocery.list(
            storeId: mapping.familyhubStoreID, includePurchased: true)
        let appleItems = try await appleAsync
        let fhItems = try await fhAsync

        let mappings = try await state.read { db in
            try GroceryMappingRecord
                .filter(Column("apple_calendar_id") == mapping.appleCalendarID)
                .fetchAll(db)
        }
        let applesByID = Dictionary(uniqueKeysWithValues: appleItems.map { ($0.id, $0) })
        let fhByID = Dictionary(uniqueKeysWithValues: fhItems.map { ($0.id, $0) })

        let handler = GroceryItemHandler(
            reminders: reminders, familyhub: familyhub,
            state: state, listMapping: mapping)

        var visitedApple = Set<String>()
        var visitedFH = Set<Int>()

        // 1. Mapped pairs
        for m in mappings {
            let apple = applesByID[m.appleReminderID]
            let fh = fhByID[m.familyhubGroceryID]
            try await handler.reconcile(apple: apple, familyhub: fh, mapping: nil)
            visitedApple.insert(m.appleReminderID)
            visitedFH.insert(m.familyhubGroceryID)
        }

        // 2. New on Apple
        for apple in appleItems where !visitedApple.contains(apple.id) {
            try await handler.reconcile(apple: apple, familyhub: nil, mapping: nil)
        }

        // 3. New on FH
        for fh in fhItems where !visitedFH.contains(fh.id) {
            try await handler.reconcile(apple: nil, familyhub: fh, mapping: nil)
        }

        // 4. Update list-mapping timestamp
        var updated = mapping
        updated.lastSyncedAt = Date()
        try await state.write { db in try updated.update(db) }
    }
}
```

- [ ] **Step 3: Run — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 4: Commit**

```bash
git add Sources/RemsyncCore/Sync/GroceryListSyncStrategy.swift Tests/RemsyncCoreTests/GroceryListStrategyTests.swift
git commit -m "feat(sync): GroceryListSyncStrategy"
```

---

## Task 8: SyncCoordinator routes grocery mappings

**Files:**
- Modify: `Sources/RemsyncCore/Sync/SyncCoordinator.swift`
- Modify: `Tests/RemsyncCoreTests/SyncCoordinatorTests.swift`

- [ ] **Step 1: Update the existing Phase 1 grocery-skip test to assert grocery now syncs**

In `SyncCoordinatorTests.swift`, replace `coordinatorSkipsGroceryMappingsInPhase1` with:

```swift
@Test func coordinatorRoutesGroceryMappings() async throws {
    let state = try StateStore(path: .inMemory)
    let reminders = MockRemindersClient()
    reminders.installedCalendars = [MockCalendar(id: "g", title: "Groceries")]
    let fh = InMemoryFamilyHubClient()

    let grocery = ListMappingRecord(
        appleCalendarID: "g", appleCalendarTitle: "G", kind: .grocery,
        familyhubListID: nil, familyhubStoreID: 5,
        enabled: true, lastSyncedAt: nil)
    try await state.write { db in try grocery.insert(db) }
    _ = try await reminders.create(inCalendarID: "g", draft: ReminderDraft(title: "Milk"))

    let coordinator = SyncCoordinator(state: state, reminders: reminders, familyhub: fh)
    try await coordinator.runOnce()

    let allFH = try await fh.grocery.list(storeId: 5, includePurchased: false)
    #expect(allFH.contains { $0.name == "Milk" })
}
```

- [ ] **Step 2: Update `SyncCoordinator.runMapping`**

Replace the existing `runMapping`:

```swift
private func runMapping(_ mapping: ListMappingRecord) async throws {
    switch mapping.kind {
    case .task:
        let strategy = TaskListSyncStrategy(
            mapping: mapping, reminders: reminders,
            familyhub: familyhub, state: state)
        try await strategy.runSync()
    case .grocery:
        let strategy = GroceryListSyncStrategy(
            mapping: mapping, reminders: reminders,
            familyhub: familyhub, state: state)
        try await strategy.runSync()
    }
}
```

- [ ] **Step 3: Run — expect pass**

Run: `swift test`
Expected: Grocery routing test passes; Phase 1 grocery-skip test is gone.

- [ ] **Step 4: Commit**

```bash
git add Sources/RemsyncCore/Sync/SyncCoordinator.swift Tests/RemsyncCoreTests/SyncCoordinatorTests.swift
git commit -m "feat(sync): SyncCoordinator routes grocery mappings to GroceryListSyncStrategy"
```

---

## Task 9: CLI — `stores` and `map-list grocery`

**Files:**
- Modify: `Sources/remsync-cli/main.swift`

- [ ] **Step 1: Add `stores` command + extend `map-list`**

In `main.swift`, in the command switch, add:

```swift
case "stores":      try await runStores()
```

In `printUsage()`, add:

```
  stores                 List FH grocery stores
  map-list <apple-cal-id> grocery <store-id>
                         Add a grocery list mapping (use 0 for "Any Store")
```

Implement `runStores`:

```swift
static func runStores() async throws {
    let cfg = try loadConfig()
    let keychain = KeychainTokenStore()
    guard let token = try keychain.token(for: cfg.familyhub.bearerTokenKeychainID) else {
        throw RemsyncError.configInvalid(reason: "no FH token; run `remsync init`")
    }
    let client = FamilyHubHTTPClient(baseURL: cfg.familyhub.baseURL, tokenProvider: { token })
    let stores = try await client.stores.list()
    if stores.isEmpty {
        print("No stores configured in FamilyHub.")
        return
    }
    print("FH grocery stores:")
    for s in stores {
        print("  \(s.id)  \(s.emoji) \(s.name)")
    }
}
```

Extend `runMapList` to handle the grocery kind:

```swift
static func runMapList(args: [String]) async throws {
    guard args.count >= 3 else {
        throw RemsyncError.configInvalid(
            reason: "usage: map-list <apple-cal-id> [task <fh-list-id> | grocery <store-id-or-0>]")
    }
    let appleCalID = args[0]
    let kindArg = args[1]
    guard let n = Int(args[2]) else {
        throw RemsyncError.configInvalid(reason: "third arg must be an integer id (0 = Any Store)")
    }
    let cfg = try loadConfig()
    let _ = try (try? KeychainTokenStore().token(for: cfg.familyhub.bearerTokenKeychainID)) ?? ""

    let reminders = EventKitRemindersClient()
    let auth = try await reminders.requestAccess()
    guard auth == .authorized else { throw RemsyncError.eventKitDenied }
    let cals = try await reminders.calendars()
    guard let cal = cals.first(where: { $0.id == appleCalID }) else {
        throw RemsyncError.configInvalid(reason: "no Apple calendar with id \(appleCalID)")
    }

    let dbURL = ConfigStore.defaultURL()
        .deletingLastPathComponent()
        .appendingPathComponent("state.sqlite")
    let state = try StateStore(path: .file(dbURL))

    let row: ListMappingRecord
    switch kindArg {
    case "task":
        row = ListMappingRecord(
            appleCalendarID: cal.id, appleCalendarTitle: cal.title,
            kind: .task, familyhubListID: n, familyhubStoreID: nil,
            enabled: true, lastSyncedAt: nil)
    case "grocery":
        row = ListMappingRecord(
            appleCalendarID: cal.id, appleCalendarTitle: cal.title,
            kind: .grocery, familyhubListID: nil,
            familyhubStoreID: n == 0 ? nil : n,
            enabled: true, lastSyncedAt: nil)
    default:
        throw RemsyncError.configInvalid(reason: "kind must be 'task' or 'grocery'")
    }
    try await state.write { db in try row.insert(db) }
    let target = kindArg == "task" ? "FH list \(n)" : (n == 0 ? "Any Store" : "FH store \(n)")
    print("Mapped Apple '\(cal.title)' → \(kindArg) \(target)")
}
```

Update `runStatus` to print store/list distinction (the Phase 1 version already does — verify it's working).

- [ ] **Step 2: Build**

Run: `swift build`
Expected: Compiles.

- [ ] **Step 3: Commit**

```bash
git add Sources/remsync-cli/main.swift
git commit -m "feat(cli): stores command + map-list grocery kind support"
```

---

## Task 10: Smoke-test runbook addendum

**Files:**
- Modify: `docs/superpowers/plans/phase-1-smoke-test-runbook.md`

- [ ] **Step 1: Append Phase 3 verification**

```markdown

---

## Phase 3 additions: grocery sync

### Setup

1. In FamilyHub, ensure you have at least one store (e.g., "Costco") and zero
   grocery items.
2. In Reminders.app, create a list called "Costco" (or whatever store name).
3. `.build/debug/remsync stores` — note the store ID.
4. `.build/debug/remsync lists` — note the Costco Apple calendar ID.
5. `.build/debug/remsync map-list <apple-cal-id> grocery <store-id>`

### A. Apple → FH

1. Add "Bananas" to the Costco list in Reminders.app.
2. `remsync sync`
3. In FamilyHub, the grocery view for Costco should show Bananas (amount 1).

### B. FH → Apple

1. In FamilyHub, add "Apples" to Costco.
2. `remsync sync`
3. Reminders.app should show Apples in Costco.

### C. Purchase on Apple

1. Check off Bananas in Reminders.app.
2. `remsync sync`
3. In FamilyHub, Bananas should show purchased (with 4-hour undo).

### D. Sticky semantics — wait out the 4-hour window

1. Wait ~5 hours (or fast-forward by adjusting FH's clock if you control the server).
2. The purchased Bananas should have moved to FH's recent purchases.
3. `remsync sync`
4. Apple still shows Bananas as completed (NOT deleted).
5. The mapping row in `state.sqlite` should still have `is_purchased_sticky = 1`.

### E. Within-window undo

1. Add "Cheese", `remsync sync`, check off in Reminders, `remsync sync`.
2. Within 4 hours, uncheck in FamilyHub.
3. `remsync sync`
4. Reminders should show Cheese unchecked again, sticky cleared.

### F. Apple-side deletion

1. Swipe-delete Apples from Reminders.app.
2. `remsync sync`
3. FH should no longer show Apples in Costco.
```

- [ ] **Step 2: Commit**

```bash
git add docs/superpowers/plans/phase-1-smoke-test-runbook.md
git commit -m "docs: Phase 3 grocery smoke test additions"
```

---

## Done — what you have after Phase 3

- Bidirectional sync of grocery items between mapped Apple lists and FH stores
- 4-hour sticky purchased window honored (no spurious re-creates on Apple side after FH ages out)
- "Any Store" mapping via `familyhubStoreID = nil`
- Field mapping: name ↔ title, lastPurchasedAt ↔ isCompleted
- Per-spec: amount stays at 1 from sync (FH-side edits); notes/dueDate/priority/tags ignored
- CLI: `stores`, `map-list ... grocery ...`

What's next:
- **Phase 4:** tag ingestion + FH rename → Apple title rewrites
- **Phase 5:** menu bar app + UI

## Risks called out

- `GroceryItemHandler` doesn't currently check `/api/grocery/recent` to recover from the case where the user deletes the Apple reminder (signaling "remove from recent" desire) while the item is in the 4-hour undo window. For now, Apple-side deletion always cascades to `/api/grocery/{id}` delete; if the item already moved to recent, FH returns 404, which we currently treat as error. This is rare; revisit if users hit it.
- `FHGroceryAPI` exposes `recent(days:)` but no current code calls it. Reserved for future analytics / "didn't restock" detection.
- The `purchased: bool` patch shape is per the openapi snippet — verify against the live FH instance at smoke-test time. If the shape is `lastPurchasedAt: timestamp | null` instead, adjust `FHGroceryPatch`.
