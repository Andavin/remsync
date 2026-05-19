# remsync Phase 1: Foundation + Non-Recurring Task Sync Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Swift Package + macOS CLI that bidirectionally syncs non-recurring tasks between Apple Reminders and FamilyHub, validating the architecture end-to-end before layering recurring tasks, grocery, tags, and UI in later phases.

**Architecture:** A Swift Package containing `RemsyncCore` (all sync logic, fully unit-testable) plus a thin `remsync-cli` executable target. Layered design per the spec: UI/coordinator → strategy → item handler → translation + adapters → persistence. Strategy/handler classes follow single-responsibility-principle; conflict resolution and field mapping are pure functions used by handlers.

**Tech Stack:** Swift 6.0+, Swift Package Manager, GRDB.swift (SQLite), Yams (YAML), KeychainAccess (Keychain), Swift Testing framework (`import Testing`), EventKit, URLSession.

**Reference spec:** `docs/superpowers/specs/2026-05-19-remsync-design.md`

---

## Phase 1 Scope

**Included:** Project scaffold; Logger; ConfigStore (YAML); KeychainTokenStore; StateStore with `list_mapping` and `task_mapping` tables; FHTask/FHList models; PriorityMapper, FieldMapper, SnapshotHasher; ConflictResolver; FamilyHubClient (tasks API only); RemindersClient (protocol + EventKit impl + mock); NonRecurringTaskItemHandler covering all 8 identity cases; TaskListSyncStrategy; SyncCoordinator (single-pass); CLI entrypoint with `sync`, `init`, `status` commands.

**Deferred to later phases:** Recurring tasks (Phase 2), grocery sync (Phase 3), tag sync (Phase 4), reconciliation wizard (Phase 5), menu bar UI (Phase 6).

## File Structure

```
remsync/
├── Package.swift
├── Sources/
│   ├── RemsyncCore/
│   │   ├── Logging/
│   │   │   └── Log.swift                       — os.Logger wrapper with categories
│   │   ├── Errors/
│   │   │   └── RemsyncError.swift              — shared error enum
│   │   ├── Config/
│   │   │   ├── Config.swift                    — Codable model for config.yaml
│   │   │   ├── ConfigStore.swift               — load/save/defaults
│   │   │   └── KeychainTokenStore.swift        — Keychain wrapper for FH token
│   │   ├── Persistence/
│   │   │   ├── StateStore.swift                — actor, opens DB, runs migrations
│   │   │   ├── Migrations.swift                — schema migration definitions
│   │   │   ├── ListMappingRecord.swift         — Codable+FetchableRecord
│   │   │   └── TaskMappingRecord.swift         — Codable+FetchableRecord
│   │   ├── Models/
│   │   │   ├── FHTask.swift
│   │   │   ├── FHList.swift
│   │   │   ├── FHTaskDraft.swift               — create payload
│   │   │   ├── FHTaskPatch.swift               — update payload
│   │   │   └── ReminderDraft.swift             — Apple-side write model
│   │   ├── Translation/
│   │   │   ├── PriorityMapper.swift            — pure
│   │   │   ├── FieldMapper.swift               — pure, EKReminder ↔ FHTask
│   │   │   └── SnapshotHasher.swift            — pure, per-field hashes
│   │   ├── Sync/
│   │   │   ├── ConflictResolver.swift          — per-field winner decision
│   │   │   ├── ItemHandler.swift               — protocol
│   │   │   ├── NonRecurringTaskItemHandler.swift
│   │   │   ├── ListSyncStrategy.swift          — protocol
│   │   │   ├── TaskListSyncStrategy.swift
│   │   │   └── SyncCoordinator.swift
│   │   └── Adapters/
│   │       ├── FamilyHubClient.swift           — protocol + sub-protocols
│   │       ├── FamilyHubHTTPClient.swift       — URLSession impl
│   │       ├── RemindersClient.swift           — protocol
│   │       ├── EventKitRemindersClient.swift   — real impl
│   │       └── MockRemindersClient.swift       — test-only impl
│   └── remsync-cli/
│       └── main.swift                          — argument parsing + dispatch
└── Tests/
    └── RemsyncCoreTests/
        ├── ConfigTests.swift
        ├── PersistenceTests.swift
        ├── ModelDecodingTests.swift
        ├── PriorityMapperTests.swift
        ├── FieldMapperTests.swift
        ├── SnapshotHasherTests.swift
        ├── ConflictResolverTests.swift
        ├── FamilyHubClientTests.swift          — uses URLProtocol stub
        ├── NonRecurringHandlerTests.swift
        ├── TaskListStrategyTests.swift
        └── SyncCoordinatorTests.swift
```

---

## Task 1: Project scaffold and dependencies

**Files:**
- Create: `Package.swift`
- Create: `Sources/RemsyncCore/.gitkeep`
- Create: `Sources/remsync-cli/.gitkeep`
- Create: `Tests/RemsyncCoreTests/.gitkeep`
- Create: `.gitignore`

- [ ] **Step 1: Write `Package.swift`**

```swift
// swift-tools-version: 6.0
import PackageDescription

let package = Package(
    name: "remsync",
    platforms: [.macOS(.v14)],
    products: [
        .library(name: "RemsyncCore", targets: ["RemsyncCore"]),
        .executable(name: "remsync", targets: ["remsync-cli"])
    ],
    dependencies: [
        .package(url: "https://github.com/groue/GRDB.swift.git", from: "6.29.0"),
        .package(url: "https://github.com/jpsim/Yams.git", from: "5.1.3"),
        .package(url: "https://github.com/kishikawakatsumi/KeychainAccess.git", from: "4.2.2")
    ],
    targets: [
        .target(
            name: "RemsyncCore",
            dependencies: [
                .product(name: "GRDB", package: "GRDB.swift"),
                "Yams",
                "KeychainAccess"
            ]
        ),
        .executableTarget(
            name: "remsync-cli",
            dependencies: ["RemsyncCore"]
        ),
        .testTarget(
            name: "RemsyncCoreTests",
            dependencies: ["RemsyncCore"]
        )
    ]
)
```

- [ ] **Step 2: Write `.gitignore`**

```
.build/
.swiftpm/
*.xcodeproj/
DerivedData/
.DS_Store
Package.resolved
```

- [ ] **Step 3: Create empty placeholders so the targets resolve**

Create three empty `.gitkeep` files at `Sources/RemsyncCore/.gitkeep`, `Sources/remsync-cli/.gitkeep`, `Tests/RemsyncCoreTests/.gitkeep`.

Then create `Sources/remsync-cli/main.swift` with a placeholder:

```swift
import Foundation

print("remsync — placeholder, see Task 25")
```

Create `Sources/RemsyncCore/Placeholder.swift`:

```swift
// Placeholder file so RemsyncCore target builds before Task 2.
public enum RemsyncCorePlaceholder {}
```

Create `Tests/RemsyncCoreTests/PlaceholderTests.swift`:

```swift
import Testing
@testable import RemsyncCore

@Test func placeholderExists() {
    _ = RemsyncCorePlaceholder.self
}
```

- [ ] **Step 4: Resolve dependencies and build**

Run: `swift build`
Expected: Compiles, downloads GRDB/Yams/KeychainAccess, produces a `remsync` executable in `.build/debug/`.

Run: `swift test`
Expected: 1 test passes.

- [ ] **Step 5: Commit**

```bash
git add Package.swift .gitignore Sources/ Tests/
git commit -m "feat(scaffold): swift package skeleton with GRDB, Yams, KeychainAccess"
```

---

## Task 2: Logger

**Files:**
- Create: `Sources/RemsyncCore/Logging/Log.swift`
- Delete: `Sources/RemsyncCore/Placeholder.swift`
- Modify: `Tests/RemsyncCoreTests/PlaceholderTests.swift` (rename / replace)

- [ ] **Step 1: Write the test**

Create `Tests/RemsyncCoreTests/LogTests.swift`:

```swift
import Testing
@testable import RemsyncCore

@Test func loggersExistForEachCategory() {
    _ = Log.sync
    _ = Log.eventkit
    _ = Log.familyhub
    _ = Log.persistence
    _ = Log.cli
}

@Test func canLogAtEachLevel() {
    // Smoke test — verifies the API compiles and doesn't crash.
    Log.sync.debug("debug message")
    Log.sync.info("info message")
    Log.sync.warning("warning message")
    Log.sync.error("error message")
}
```

Delete `Tests/RemsyncCoreTests/PlaceholderTests.swift`.

- [ ] **Step 2: Run tests — expect failure**

Run: `swift test`
Expected: Compile error, `Log` not found.

- [ ] **Step 3: Implement `Log.swift`**

```swift
import Foundation
import os

/// Namespaced loggers, one per subsystem area. Use the static instances
/// directly: `Log.sync.info("pass started")`.
public enum Log {
    private static let subsystem = "com.andavin.remsync"

    public static let sync       = Logger(subsystem: subsystem, category: "sync")
    public static let eventkit   = Logger(subsystem: subsystem, category: "eventkit")
    public static let familyhub  = Logger(subsystem: subsystem, category: "familyhub")
    public static let persistence = Logger(subsystem: subsystem, category: "persistence")
    public static let cli        = Logger(subsystem: subsystem, category: "cli")
}
```

Delete `Sources/RemsyncCore/Placeholder.swift`.

- [ ] **Step 4: Run tests — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Logging/ Tests/RemsyncCoreTests/LogTests.swift
git rm Sources/RemsyncCore/Placeholder.swift Tests/RemsyncCoreTests/PlaceholderTests.swift
git commit -m "feat(logging): add namespaced os.Logger wrappers"
```

---

## Task 3: Shared error types

**Files:**
- Create: `Sources/RemsyncCore/Errors/RemsyncError.swift`
- Create: `Tests/RemsyncCoreTests/RemsyncErrorTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
@testable import RemsyncCore

@Test func errorsHaveLocalizedDescriptions() {
    let err = RemsyncError.configMissing(path: "/x/y/z.yaml")
    #expect(err.errorDescription?.contains("z.yaml") == true)
}

@Test func equalityWorksForRouting() {
    #expect(RemsyncError.unauthorized == RemsyncError.unauthorized)
    #expect(RemsyncError.unauthorized != RemsyncError.eventKitDenied)
}
```

- [ ] **Step 2: Run tests — expect failure**

Run: `swift test`
Expected: `RemsyncError` not found.

- [ ] **Step 3: Implement `RemsyncError.swift`**

```swift
import Foundation

public enum RemsyncError: LocalizedError, Equatable {
    case configMissing(path: String)
    case configInvalid(reason: String)
    case keychainFailure(status: OSStatus)
    case unauthorized                       // FH 401
    case familyhubHTTP(status: Int, message: String?)
    case familyhubTransport(underlying: String)
    case eventKitDenied
    case eventKitFailure(reason: String)
    case persistenceFailure(reason: String)
    case translationUnsupported(reason: String)

    public var errorDescription: String? {
        switch self {
        case .configMissing(let path):
            return "Config file not found at \(path)"
        case .configInvalid(let reason):
            return "Config invalid: \(reason)"
        case .keychainFailure(let status):
            return "Keychain operation failed (OSStatus \(status))"
        case .unauthorized:
            return "FamilyHub returned 401 — token invalid or expired"
        case .familyhubHTTP(let status, let message):
            return "FamilyHub HTTP \(status): \(message ?? "(no message)")"
        case .familyhubTransport(let underlying):
            return "FamilyHub network error: \(underlying)"
        case .eventKitDenied:
            return "Apple Reminders permission denied"
        case .eventKitFailure(let reason):
            return "EventKit failure: \(reason)"
        case .persistenceFailure(let reason):
            return "Persistence failure: \(reason)"
        case .translationUnsupported(let reason):
            return "Translation not supported: \(reason)"
        }
    }
}
```

- [ ] **Step 4: Run tests — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Errors/ Tests/RemsyncCoreTests/RemsyncErrorTests.swift
git commit -m "feat(errors): add RemsyncError enum"
```

---

## Task 4: Config model and YAML store

**Files:**
- Create: `Sources/RemsyncCore/Config/Config.swift`
- Create: `Sources/RemsyncCore/Config/ConfigStore.swift`
- Create: `Tests/RemsyncCoreTests/ConfigTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
import Foundation
@testable import RemsyncCore

@Test func loadsValidYAML() throws {
    let yaml = """
    familyhub:
      base_url: https://fh.example.lan
      bearer_token_keychain_id: remsync.familyhub.token
    sync:
      interval_seconds: 30
      enable_eventkit_notifications: true
    logging:
      level: info
      file: ~/Library/Logs/remsync/remsync.log
    """
    let url = try writeTempFile(contents: yaml, ext: "yaml")
    let config = try ConfigStore.load(from: url)
    #expect(config.familyhub.baseURL.absoluteString == "https://fh.example.lan")
    #expect(config.sync.intervalSeconds == 30)
    #expect(config.logging.level == .info)
}

@Test func missingFileThrowsConfigMissing() {
    let url = URL(fileURLWithPath: "/tmp/definitely-not-here-\(UUID().uuidString).yaml")
    do {
        _ = try ConfigStore.load(from: url)
        Issue.record("Expected throw")
    } catch let err as RemsyncError {
        #expect(err == RemsyncError.configMissing(path: url.path))
    } catch {
        Issue.record("Wrong error: \(error)")
    }
}

@Test func invalidYAMLThrowsConfigInvalid() throws {
    let url = try writeTempFile(contents: "not: valid: yaml: at: all", ext: "yaml")
    do {
        _ = try ConfigStore.load(from: url)
        Issue.record("Expected throw")
    } catch let err as RemsyncError {
        if case .configInvalid = err { /* ok */ } else { Issue.record("Wrong case: \(err)") }
    }
}

@Test func roundTripWriteAndRead() throws {
    let original = Config(
        familyhub: .init(baseURL: URL(string: "https://x.lan")!,
                          bearerTokenKeychainID: "id"),
        sync: .init(intervalSeconds: 45, enableEventKitNotifications: false),
        logging: .init(level: .debug, file: "~/log.txt")
    )
    let url = try writeTempFile(contents: "", ext: "yaml")
    try ConfigStore.save(original, to: url)
    let loaded = try ConfigStore.load(from: url)
    #expect(loaded == original)
}

private func writeTempFile(contents: String, ext: String) throws -> URL {
    let url = FileManager.default.temporaryDirectory
        .appendingPathComponent("remsync-test-\(UUID().uuidString).\(ext)")
    try contents.write(to: url, atomically: true, encoding: .utf8)
    return url
}
```

- [ ] **Step 2: Run tests — expect failure**

Run: `swift test`
Expected: `Config`, `ConfigStore` not found.

- [ ] **Step 3: Implement `Config.swift`**

```swift
import Foundation

public struct Config: Codable, Equatable {
    public var familyhub: FamilyHub
    public var sync: Sync
    public var logging: Logging

    public struct FamilyHub: Codable, Equatable {
        public var baseURL: URL
        public var bearerTokenKeychainID: String

        enum CodingKeys: String, CodingKey {
            case baseURL = "base_url"
            case bearerTokenKeychainID = "bearer_token_keychain_id"
        }

        public init(baseURL: URL, bearerTokenKeychainID: String) {
            self.baseURL = baseURL
            self.bearerTokenKeychainID = bearerTokenKeychainID
        }
    }

    public struct Sync: Codable, Equatable {
        public var intervalSeconds: Int
        public var enableEventKitNotifications: Bool

        enum CodingKeys: String, CodingKey {
            case intervalSeconds = "interval_seconds"
            case enableEventKitNotifications = "enable_eventkit_notifications"
        }

        public init(intervalSeconds: Int, enableEventKitNotifications: Bool) {
            self.intervalSeconds = intervalSeconds
            self.enableEventKitNotifications = enableEventKitNotifications
        }
    }

    public enum LogLevel: String, Codable, Equatable {
        case debug, info, warning, error
    }

    public struct Logging: Codable, Equatable {
        public var level: LogLevel
        public var file: String

        public init(level: LogLevel, file: String) {
            self.level = level
            self.file = file
        }
    }

    public init(familyhub: FamilyHub, sync: Sync, logging: Logging) {
        self.familyhub = familyhub
        self.sync = sync
        self.logging = logging
    }

    public static var defaultValues: Config {
        Config(
            familyhub: .init(
                baseURL: URL(string: "http://localhost:3000")!,
                bearerTokenKeychainID: "remsync.familyhub.token"),
            sync: .init(intervalSeconds: 30, enableEventKitNotifications: true),
            logging: .init(level: .info, file: "~/Library/Logs/remsync/remsync.log")
        )
    }
}
```

- [ ] **Step 4: Implement `ConfigStore.swift`**

```swift
import Foundation
import Yams

public enum ConfigStore {
    public static func load(from url: URL) throws -> Config {
        guard FileManager.default.fileExists(atPath: url.path) else {
            throw RemsyncError.configMissing(path: url.path)
        }
        let data: Data
        do {
            data = try Data(contentsOf: url)
        } catch {
            throw RemsyncError.configInvalid(reason: "could not read file: \(error)")
        }
        let decoder = YAMLDecoder()
        do {
            return try decoder.decode(Config.self, from: data)
        } catch {
            throw RemsyncError.configInvalid(reason: "YAML decode failed: \(error)")
        }
    }

    public static func save(_ config: Config, to url: URL) throws {
        let encoder = YAMLEncoder()
        let yaml: String
        do {
            yaml = try encoder.encode(config)
        } catch {
            throw RemsyncError.configInvalid(reason: "YAML encode failed: \(error)")
        }
        let dir = url.deletingLastPathComponent()
        try? FileManager.default.createDirectory(at: dir, withIntermediateDirectories: true)
        try yaml.write(to: url, atomically: true, encoding: .utf8)
    }

    /// Standard config location: `~/Library/Application Support/remsync/config.yaml`.
    public static func defaultURL() -> URL {
        let appSupport = FileManager.default.urls(for: .applicationSupportDirectory, in: .userDomainMask)[0]
        return appSupport.appendingPathComponent("remsync/config.yaml")
    }
}
```

- [ ] **Step 5: Run tests — expect pass**

Run: `swift test`
Expected: All ConfigTests pass.

- [ ] **Step 6: Commit**

```bash
git add Sources/RemsyncCore/Config/ Tests/RemsyncCoreTests/ConfigTests.swift
git commit -m "feat(config): Codable YAML config model + ConfigStore load/save"
```

---

## Task 5: Keychain token storage

**Files:**
- Create: `Sources/RemsyncCore/Config/KeychainTokenStore.swift`
- Create: `Tests/RemsyncCoreTests/KeychainTokenStoreTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
@testable import RemsyncCore

@Test func keychainStoreProtocolRoundTrip() throws {
    let mock = InMemoryTokenStore()
    try mock.setToken("fh_abc123", for: "test.id")
    #expect(try mock.token(for: "test.id") == "fh_abc123")
    try mock.clearToken(for: "test.id")
    #expect(try mock.token(for: "test.id") == nil)
}

@Test func realKeychainStoreCompiles() {
    // Smoke test: actually writing to Keychain in CI is messy; just
    // ensure the type exists and a default instance can be constructed.
    let store = KeychainTokenStore(service: "remsync.test")
    _ = store
}

private final class InMemoryTokenStore: TokenStore {
    private var storage: [String: String] = [:]
    func setToken(_ token: String, for id: String) throws { storage[id] = token }
    func token(for id: String) throws -> String? { storage[id] }
    func clearToken(for id: String) throws { storage.removeValue(forKey: id) }
}
```

- [ ] **Step 2: Run tests — expect failure**

Run: `swift test`
Expected: `TokenStore`, `KeychainTokenStore` not found.

- [ ] **Step 3: Implement `KeychainTokenStore.swift`**

```swift
import Foundation
import KeychainAccess

/// Abstract token storage so non-Keychain backends (in-memory for tests) can be used.
public protocol TokenStore {
    func setToken(_ token: String, for id: String) throws
    func token(for id: String) throws -> String?
    func clearToken(for id: String) throws
}

public struct KeychainTokenStore: TokenStore {
    private let keychain: Keychain

    public init(service: String = "remsync") {
        self.keychain = Keychain(service: service)
    }

    public func setToken(_ token: String, for id: String) throws {
        do { try keychain.set(token, key: id) }
        catch { throw RemsyncError.keychainFailure(status: -1) }
    }

    public func token(for id: String) throws -> String? {
        do { return try keychain.get(id) }
        catch { throw RemsyncError.keychainFailure(status: -1) }
    }

    public func clearToken(for id: String) throws {
        do { try keychain.remove(id) }
        catch { throw RemsyncError.keychainFailure(status: -1) }
    }
}
```

- [ ] **Step 4: Run tests — expect pass**

Run: `swift test`
Expected: All tests pass (real Keychain not exercised by tests).

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Config/KeychainTokenStore.swift Tests/RemsyncCoreTests/KeychainTokenStoreTests.swift
git commit -m "feat(config): TokenStore protocol + Keychain implementation"
```

---

## Task 6: SQLite schema + StateStore open/migrate

**Files:**
- Create: `Sources/RemsyncCore/Persistence/Migrations.swift`
- Create: `Sources/RemsyncCore/Persistence/StateStore.swift`
- Create: `Tests/RemsyncCoreTests/PersistenceTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
import Foundation
import GRDB
@testable import RemsyncCore

@Test func opensFreshInMemoryDBAndMigrates() async throws {
    let store = try StateStore(path: .inMemory)
    let exists = try await store.read { db in
        try db.tableExists("list_mapping")
    }
    #expect(exists)
}

@Test func reopeningPersistedDBKeepsSchema() async throws {
    let tmpDir = FileManager.default.temporaryDirectory
        .appendingPathComponent("remsync-test-\(UUID().uuidString)")
    try FileManager.default.createDirectory(at: tmpDir, withIntermediateDirectories: true)
    defer { try? FileManager.default.removeItem(at: tmpDir) }
    let dbURL = tmpDir.appendingPathComponent("state.sqlite")

    let store1 = try StateStore(path: .file(dbURL))
    _ = store1
    let store2 = try StateStore(path: .file(dbURL))
    let exists = try await store2.read { db in
        try db.tableExists("task_mapping") && try db.tableExists("list_mapping")
    }
    #expect(exists)
}
```

- [ ] **Step 2: Run tests — expect failure**

Run: `swift test`
Expected: `StateStore` not found.

- [ ] **Step 3: Implement `Migrations.swift`**

```swift
import GRDB

enum Migrations {
    static func register(in migrator: inout DatabaseMigrator) {
        migrator.registerMigration("v1_initial_schema") { db in
            try db.create(table: "list_mapping") { t in
                t.primaryKey("apple_calendar_id", .text)
                t.column("apple_calendar_title", .text).notNull()
                t.column("kind", .text).notNull().check(["task", "grocery"].contains)
                t.column("familyhub_list_id", .integer)
                t.column("familyhub_store_id", .integer)
                t.column("enabled", .integer).notNull().defaults(to: 1)
                t.column("last_synced_at", .text)
                t.check(
                    sql: """
                    (kind = 'task'    AND familyhub_list_id IS NOT NULL AND familyhub_store_id IS NULL)
                    OR
                    (kind = 'grocery' AND familyhub_list_id IS NULL)
                    """
                )
            }

            try db.create(table: "task_mapping") { t in
                t.primaryKey("apple_reminder_id", .text)
                t.column("familyhub_task_id", .integer).notNull().unique()
                t.column("apple_calendar_id", .text)
                    .notNull()
                    .references("list_mapping", onDelete: .cascade)
                t.column("apple_snapshot_hash", .text).notNull()
                t.column("familyhub_snapshot_hash", .text).notNull()
                t.column("title_hash", .text)
                t.column("notes_hash", .text)
                t.column("due_at_hash", .text)
                t.column("priority_hash", .text)
                t.column("completed_hash", .text)
                t.column("tags_hash", .text)
                t.column("last_synced_at", .text).notNull()
                t.column("previous_apple_reminder_id", .text)
            }

            try db.create(table: "sync_state") { t in
                t.primaryKey("key", .text)
                t.column("value", .text).notNull()
            }
        }
    }
}
```

- [ ] **Step 4: Implement `StateStore.swift`**

```swift
import Foundation
import GRDB

public enum StateStorePath {
    case inMemory
    case file(URL)
}

/// Serialized SQLite access. Wraps GRDB's DatabaseQueue.
public actor StateStore {
    private let queue: DatabaseQueue

    public init(path: StateStorePath) throws {
        switch path {
        case .inMemory:
            queue = try DatabaseQueue()
        case .file(let url):
            try FileManager.default.createDirectory(
                at: url.deletingLastPathComponent(),
                withIntermediateDirectories: true)
            queue = try DatabaseQueue(path: url.path)
        }
        var migrator = DatabaseMigrator()
        Migrations.register(in: &migrator)
        try migrator.migrate(queue)
    }

    public func read<T: Sendable>(_ block: @Sendable (Database) throws -> T) async throws -> T {
        try queue.read(block)
    }

    public func write<T: Sendable>(_ block: @Sendable (Database) throws -> T) async throws -> T {
        try queue.write(block)
    }
}
```

- [ ] **Step 5: Run tests — expect pass**

Run: `swift test`
Expected: All persistence tests pass.

- [ ] **Step 6: Commit**

```bash
git add Sources/RemsyncCore/Persistence/ Tests/RemsyncCoreTests/PersistenceTests.swift
git commit -m "feat(persistence): StateStore actor with GRDB and v1 schema migration"
```

---

## Task 7: ListMapping record + CRUD

**Files:**
- Create: `Sources/RemsyncCore/Persistence/ListMappingRecord.swift`
- Modify: `Tests/RemsyncCoreTests/PersistenceTests.swift`

- [ ] **Step 1: Write the test (append to `PersistenceTests.swift`)**

```swift
@Test func canInsertAndFetchTaskListMapping() async throws {
    let store = try StateStore(path: .inMemory)
    let row = ListMappingRecord(
        appleCalendarID: "cal-1",
        appleCalendarTitle: "Chores",
        kind: .task,
        familyhubListID: 42,
        familyhubStoreID: nil,
        enabled: true,
        lastSyncedAt: nil
    )
    try await store.write { db in try row.insert(db) }
    let fetched = try await store.read { db in
        try ListMappingRecord.fetchOne(db, key: "cal-1")
    }
    #expect(fetched == row)
}

@Test func canInsertGroceryMappingWithNullStore() async throws {
    let store = try StateStore(path: .inMemory)
    let row = ListMappingRecord(
        appleCalendarID: "cal-2",
        appleCalendarTitle: "Costco",
        kind: .grocery,
        familyhubListID: nil,
        familyhubStoreID: 7,
        enabled: true,
        lastSyncedAt: nil
    )
    try await store.write { db in try row.insert(db) }
    let fetched = try await store.read { db in
        try ListMappingRecord.fetchOne(db, key: "cal-2")
    }
    #expect(fetched?.familyhubStoreID == 7)
}

@Test func rejectsTaskMappingMissingListID() async throws {
    let store = try StateStore(path: .inMemory)
    let bad = ListMappingRecord(
        appleCalendarID: "cal-3",
        appleCalendarTitle: "Bad",
        kind: .task,
        familyhubListID: nil,
        familyhubStoreID: nil,
        enabled: true,
        lastSyncedAt: nil
    )
    do {
        try await store.write { db in try bad.insert(db) }
        Issue.record("expected CHECK violation")
    } catch {
        // expected — DB CHECK constraint failed
    }
}

@Test func fetchAllReturnsRows() async throws {
    let store = try StateStore(path: .inMemory)
    let a = ListMappingRecord(appleCalendarID: "a", appleCalendarTitle: "A", kind: .task,
                              familyhubListID: 1, familyhubStoreID: nil,
                              enabled: true, lastSyncedAt: nil)
    let b = ListMappingRecord(appleCalendarID: "b", appleCalendarTitle: "B", kind: .grocery,
                              familyhubListID: nil, familyhubStoreID: 2,
                              enabled: true, lastSyncedAt: nil)
    try await store.write { db in
        try a.insert(db)
        try b.insert(db)
    }
    let all = try await store.read { db in
        try ListMappingRecord.fetchAll(db).sorted { $0.appleCalendarID < $1.appleCalendarID }
    }
    #expect(all == [a, b])
}
```

- [ ] **Step 2: Run tests — expect failure**

Run: `swift test`
Expected: `ListMappingRecord` not found.

- [ ] **Step 3: Implement `ListMappingRecord.swift`**

```swift
import Foundation
import GRDB

public enum ListMappingKind: String, Codable, DatabaseValueConvertible {
    case task, grocery
}

public struct ListMappingRecord: Codable, FetchableRecord, PersistableRecord, Equatable {
    public var appleCalendarID: String
    public var appleCalendarTitle: String
    public var kind: ListMappingKind
    public var familyhubListID: Int?
    public var familyhubStoreID: Int?
    public var enabled: Bool
    public var lastSyncedAt: Date?

    public static let databaseTableName = "list_mapping"

    enum CodingKeys: String, CodingKey {
        case appleCalendarID = "apple_calendar_id"
        case appleCalendarTitle = "apple_calendar_title"
        case kind
        case familyhubListID = "familyhub_list_id"
        case familyhubStoreID = "familyhub_store_id"
        case enabled
        case lastSyncedAt = "last_synced_at"
    }

    public init(
        appleCalendarID: String,
        appleCalendarTitle: String,
        kind: ListMappingKind,
        familyhubListID: Int?,
        familyhubStoreID: Int?,
        enabled: Bool,
        lastSyncedAt: Date?
    ) {
        self.appleCalendarID = appleCalendarID
        self.appleCalendarTitle = appleCalendarTitle
        self.kind = kind
        self.familyhubListID = familyhubListID
        self.familyhubStoreID = familyhubStoreID
        self.enabled = enabled
        self.lastSyncedAt = lastSyncedAt
    }
}
```

- [ ] **Step 4: Run tests — expect pass**

Run: `swift test`
Expected: All list-mapping tests pass.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Persistence/ListMappingRecord.swift Tests/RemsyncCoreTests/PersistenceTests.swift
git commit -m "feat(persistence): ListMappingRecord + CRUD via GRDB"
```

---

## Task 8: TaskMapping record + CRUD

**Files:**
- Create: `Sources/RemsyncCore/Persistence/TaskMappingRecord.swift`
- Modify: `Tests/RemsyncCoreTests/PersistenceTests.swift`

- [ ] **Step 1: Write the test (append)**

```swift
@Test func canInsertAndFetchTaskMapping() async throws {
    let store = try StateStore(path: .inMemory)
    let list = ListMappingRecord(
        appleCalendarID: "cal-x", appleCalendarTitle: "List X", kind: .task,
        familyhubListID: 1, familyhubStoreID: nil, enabled: true, lastSyncedAt: nil)
    let now = Date()
    let task = TaskMappingRecord(
        appleReminderID: "rem-1",
        familyhubTaskID: 100,
        appleCalendarID: "cal-x",
        appleSnapshotHash: "a-hash",
        familyhubSnapshotHash: "fh-hash",
        titleHash: "title-h",
        notesHash: nil,
        dueAtHash: nil,
        priorityHash: "p-h",
        completedHash: "c-h",
        tagsHash: nil,
        lastSyncedAt: now,
        previousAppleReminderID: nil
    )
    try await store.write { db in
        try list.insert(db)
        try task.insert(db)
    }
    let fetched = try await store.read { db in
        try TaskMappingRecord.fetchOne(db, key: "rem-1")
    }
    #expect(fetched?.familyhubTaskID == 100)
    #expect(fetched?.titleHash == "title-h")
}

@Test func deletingListCascadesTaskMappings() async throws {
    let store = try StateStore(path: .inMemory)
    let list = ListMappingRecord(
        appleCalendarID: "cal-y", appleCalendarTitle: "Y", kind: .task,
        familyhubListID: 1, familyhubStoreID: nil, enabled: true, lastSyncedAt: nil)
    let task = TaskMappingRecord(
        appleReminderID: "rem-y1", familyhubTaskID: 200, appleCalendarID: "cal-y",
        appleSnapshotHash: "a", familyhubSnapshotHash: "f",
        titleHash: nil, notesHash: nil, dueAtHash: nil,
        priorityHash: nil, completedHash: nil, tagsHash: nil,
        lastSyncedAt: Date(), previousAppleReminderID: nil)
    try await store.write { db in
        try list.insert(db)
        try task.insert(db)
        try list.delete(db)
    }
    let count = try await store.read { db in
        try TaskMappingRecord.fetchCount(db)
    }
    #expect(count == 0)
}
```

- [ ] **Step 2: Run tests — expect failure**

Run: `swift test`
Expected: `TaskMappingRecord` not found.

- [ ] **Step 3: Implement `TaskMappingRecord.swift`**

```swift
import Foundation
import GRDB

public struct TaskMappingRecord: Codable, FetchableRecord, PersistableRecord, Equatable {
    public var appleReminderID: String
    public var familyhubTaskID: Int
    public var appleCalendarID: String
    public var appleSnapshotHash: String
    public var familyhubSnapshotHash: String
    public var titleHash: String?
    public var notesHash: String?
    public var dueAtHash: String?
    public var priorityHash: String?
    public var completedHash: String?
    public var tagsHash: String?
    public var lastSyncedAt: Date
    public var previousAppleReminderID: String?

    public static let databaseTableName = "task_mapping"

    enum CodingKeys: String, CodingKey {
        case appleReminderID = "apple_reminder_id"
        case familyhubTaskID = "familyhub_task_id"
        case appleCalendarID = "apple_calendar_id"
        case appleSnapshotHash = "apple_snapshot_hash"
        case familyhubSnapshotHash = "familyhub_snapshot_hash"
        case titleHash = "title_hash"
        case notesHash = "notes_hash"
        case dueAtHash = "due_at_hash"
        case priorityHash = "priority_hash"
        case completedHash = "completed_hash"
        case tagsHash = "tags_hash"
        case lastSyncedAt = "last_synced_at"
        case previousAppleReminderID = "previous_apple_reminder_id"
    }

    public init(
        appleReminderID: String,
        familyhubTaskID: Int,
        appleCalendarID: String,
        appleSnapshotHash: String,
        familyhubSnapshotHash: String,
        titleHash: String?,
        notesHash: String?,
        dueAtHash: String?,
        priorityHash: String?,
        completedHash: String?,
        tagsHash: String?,
        lastSyncedAt: Date,
        previousAppleReminderID: String?
    ) {
        self.appleReminderID = appleReminderID
        self.familyhubTaskID = familyhubTaskID
        self.appleCalendarID = appleCalendarID
        self.appleSnapshotHash = appleSnapshotHash
        self.familyhubSnapshotHash = familyhubSnapshotHash
        self.titleHash = titleHash
        self.notesHash = notesHash
        self.dueAtHash = dueAtHash
        self.priorityHash = priorityHash
        self.completedHash = completedHash
        self.tagsHash = tagsHash
        self.lastSyncedAt = lastSyncedAt
        self.previousAppleReminderID = previousAppleReminderID
    }
}
```

- [ ] **Step 4: Run tests — expect pass**

Run: `swift test`
Expected: Task-mapping tests pass.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Persistence/TaskMappingRecord.swift Tests/RemsyncCoreTests/PersistenceTests.swift
git commit -m "feat(persistence): TaskMappingRecord with cascade-delete from list"
```

---

## Task 9: FamilyHub task/list models

**Files:**
- Create: `Sources/RemsyncCore/Models/FHTask.swift`
- Create: `Sources/RemsyncCore/Models/FHList.swift`
- Create: `Sources/RemsyncCore/Models/FHTaskDraft.swift`
- Create: `Sources/RemsyncCore/Models/FHTaskPatch.swift`
- Create: `Tests/RemsyncCoreTests/ModelDecodingTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
import Foundation
@testable import RemsyncCore

@Test func decodesTaskFromSampleJSON() throws {
    let json = """
    {
      "id": 42,
      "listId": 7,
      "assigneeId": null,
      "title": "Buy milk",
      "notes": "2%",
      "dueAt": "2026-05-20T18:00:00Z",
      "dueHasTime": true,
      "rrule": null,
      "recurFromCompletion": false,
      "priority": 2,
      "completedAt": null,
      "completedBy": null,
      "sortOrder": 0,
      "createdAt": "2026-05-19T12:00:00Z",
      "updatedAt": "2026-05-19T12:00:00Z"
    }
    """.data(using: .utf8)!
    let decoder = JSONDecoder()
    decoder.dateDecodingStrategy = .iso8601
    let task = try decoder.decode(FHTask.self, from: json)
    #expect(task.id == 42)
    #expect(task.title == "Buy milk")
    #expect(task.priority == 2)
    #expect(task.rrule == nil)
}

@Test func decodesListFromSampleJSON() throws {
    let json = """
    {
      "id": 7,
      "name": "Chores",
      "color": "blue",
      "ownerId": null,
      "kind": "chores",
      "system": "none",
      "displayOrder": 1
    }
    """.data(using: .utf8)!
    let list = try JSONDecoder().decode(FHList.self, from: json)
    #expect(list.kind == .chores)
    #expect(list.name == "Chores")
}

@Test func encodesTaskDraftWithRequiredFields() throws {
    let draft = FHTaskDraft(
        listId: 7,
        title: "Test",
        assigneeId: nil,
        notes: nil,
        dueAt: nil,
        dueHasTime: false,
        rrule: nil,
        recurFromCompletion: false,
        priority: 0,
        sortOrder: 0,
        tagIds: nil
    )
    let encoder = JSONEncoder()
    encoder.dateEncodingStrategy = .iso8601
    let data = try encoder.encode(draft)
    let dict = try JSONSerialization.jsonObject(with: data) as! [String: Any]
    #expect(dict["listId"] as? Int == 7)
    #expect(dict["title"] as? String == "Test")
}
```

- [ ] **Step 2: Run tests — expect failure**

Run: `swift test`
Expected: `FHTask` not found.

- [ ] **Step 3: Implement `FHTask.swift`**

```swift
import Foundation

public struct FHTask: Codable, Equatable, Sendable {
    public let id: Int
    public let listId: Int
    public let assigneeId: Int?
    public let title: String
    public let notes: String?
    public let dueAt: Date?
    public let dueHasTime: Bool
    public let rrule: String?
    public let recurFromCompletion: Bool
    public let priority: Int
    public let completedAt: Date?
    public let completedBy: Int?
    public let sortOrder: Int
    public let createdAt: Date
    public let updatedAt: Date

    public init(
        id: Int, listId: Int, assigneeId: Int?, title: String, notes: String?,
        dueAt: Date?, dueHasTime: Bool, rrule: String?, recurFromCompletion: Bool,
        priority: Int, completedAt: Date?, completedBy: Int?, sortOrder: Int,
        createdAt: Date, updatedAt: Date
    ) {
        self.id = id; self.listId = listId; self.assigneeId = assigneeId
        self.title = title; self.notes = notes; self.dueAt = dueAt
        self.dueHasTime = dueHasTime; self.rrule = rrule
        self.recurFromCompletion = recurFromCompletion
        self.priority = priority; self.completedAt = completedAt
        self.completedBy = completedBy; self.sortOrder = sortOrder
        self.createdAt = createdAt; self.updatedAt = updatedAt
    }
}
```

- [ ] **Step 4: Implement `FHList.swift`**

```swift
import Foundation

public struct FHList: Codable, Equatable, Sendable {
    public enum Kind: String, Codable, Equatable, Sendable {
        case chores, grocery, general
    }
    public enum System: String, Codable, Equatable, Sendable {
        case none, inbox
    }
    public let id: Int
    public let name: String
    public let color: String
    public let ownerId: Int?
    public let kind: Kind
    public let system: System
    public let displayOrder: Int

    public init(id: Int, name: String, color: String, ownerId: Int?,
                kind: Kind, system: System, displayOrder: Int) {
        self.id = id; self.name = name; self.color = color
        self.ownerId = ownerId; self.kind = kind
        self.system = system; self.displayOrder = displayOrder
    }
}
```

- [ ] **Step 5: Implement `FHTaskDraft.swift`**

```swift
import Foundation

public struct FHTaskDraft: Codable, Equatable, Sendable {
    public let listId: Int
    public let title: String
    public let assigneeId: Int?
    public let notes: String?
    public let dueAt: Date?
    public let dueHasTime: Bool
    public let rrule: String?
    public let recurFromCompletion: Bool
    public let priority: Int
    public let sortOrder: Int
    public let tagIds: [Int]?

    public init(
        listId: Int, title: String, assigneeId: Int?, notes: String?,
        dueAt: Date?, dueHasTime: Bool, rrule: String?, recurFromCompletion: Bool,
        priority: Int, sortOrder: Int, tagIds: [Int]?
    ) {
        self.listId = listId; self.title = title; self.assigneeId = assigneeId
        self.notes = notes; self.dueAt = dueAt; self.dueHasTime = dueHasTime
        self.rrule = rrule; self.recurFromCompletion = recurFromCompletion
        self.priority = priority; self.sortOrder = sortOrder; self.tagIds = tagIds
    }
}
```

- [ ] **Step 6: Implement `FHTaskPatch.swift`**

```swift
import Foundation

/// Partial update. Nil means "field unspecified — leave as is".
/// To set a field to null on the server, send a JSON null, which we
/// model with `Optional<Optional<T>>` via the `OptionalProperty` wrapper.
public struct FHTaskPatch: Encodable, Equatable, Sendable {
    public var listId: Int?
    public var title: String?
    public var assigneeId: OptionalProperty<Int>?
    public var notes: OptionalProperty<String>?
    public var dueAt: OptionalProperty<Date>?
    public var dueHasTime: Bool?
    public var rrule: OptionalProperty<String>?
    public var recurFromCompletion: Bool?
    public var priority: Int?
    public var sortOrder: Int?
    public var tagIds: [Int]?

    public init() {}

    public func encode(to encoder: Encoder) throws {
        var c = encoder.container(keyedBy: CodingKeys.self)
        if let v = listId { try c.encode(v, forKey: .listId) }
        if let v = title { try c.encode(v, forKey: .title) }
        if let v = assigneeId { try v.encode(to: &c, key: .assigneeId) }
        if let v = notes { try v.encode(to: &c, key: .notes) }
        if let v = dueAt { try v.encode(to: &c, key: .dueAt) }
        if let v = dueHasTime { try c.encode(v, forKey: .dueHasTime) }
        if let v = rrule { try v.encode(to: &c, key: .rrule) }
        if let v = recurFromCompletion { try c.encode(v, forKey: .recurFromCompletion) }
        if let v = priority { try c.encode(v, forKey: .priority) }
        if let v = sortOrder { try c.encode(v, forKey: .sortOrder) }
        if let v = tagIds { try c.encode(v, forKey: .tagIds) }
    }

    enum CodingKeys: String, CodingKey {
        case listId, title, assigneeId, notes, dueAt, dueHasTime, rrule
        case recurFromCompletion, priority, sortOrder, tagIds
    }
}

/// Wrapper distinguishing "set to a value" from "set to null".
public enum OptionalProperty<T: Encodable & Equatable & Sendable>: Equatable, Sendable {
    case value(T)
    case null

    func encode(to container: inout KeyedEncodingContainer<FHTaskPatch.CodingKeys>,
                key: FHTaskPatch.CodingKeys) throws {
        switch self {
        case .value(let v): try container.encode(v, forKey: key)
        case .null:         try container.encodeNil(forKey: key)
        }
    }
}
```

- [ ] **Step 7: Run tests — expect pass**

Run: `swift test`
Expected: Model tests pass.

- [ ] **Step 8: Commit**

```bash
git add Sources/RemsyncCore/Models/ Tests/RemsyncCoreTests/ModelDecodingTests.swift
git commit -m "feat(models): FHTask, FHList, FHTaskDraft, FHTaskPatch"
```

---

## Task 10: PriorityMapper

**Files:**
- Create: `Sources/RemsyncCore/Translation/PriorityMapper.swift`
- Create: `Tests/RemsyncCoreTests/PriorityMapperTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
@testable import RemsyncCore

@Test func priorityToAppleExhaustive() {
    #expect(PriorityMapper.toApple(0) == 0)
    #expect(PriorityMapper.toApple(1) == 9)
    #expect(PriorityMapper.toApple(2) == 5)
    #expect(PriorityMapper.toApple(3) == 1)
    #expect(PriorityMapper.toApple(99) == 0)   // out-of-range → 0
}

@Test func priorityFromAppleAcceptsFullRange() {
    #expect(PriorityMapper.fromApple(0) == 0)
    #expect(PriorityMapper.fromApple(1) == 3)
    #expect(PriorityMapper.fromApple(2) == 3)
    #expect(PriorityMapper.fromApple(3) == 3)
    #expect(PriorityMapper.fromApple(4) == 2)
    #expect(PriorityMapper.fromApple(5) == 2)
    #expect(PriorityMapper.fromApple(6) == 2)
    #expect(PriorityMapper.fromApple(7) == 1)
    #expect(PriorityMapper.fromApple(8) == 1)
    #expect(PriorityMapper.fromApple(9) == 1)
    #expect(PriorityMapper.fromApple(99) == 0)
}

@Test func roundTripsForCanonicalValues() {
    for fh in 0...3 {
        let ek = PriorityMapper.toApple(fh)
        #expect(PriorityMapper.fromApple(ek) == fh)
    }
}
```

- [ ] **Step 2: Run tests — expect failure**

Run: `swift test`
Expected: `PriorityMapper` not found.

- [ ] **Step 3: Implement `PriorityMapper.swift`**

```swift
public enum PriorityMapper {
    /// FamilyHub priority (0=none, 1=low, 2=medium, 3=high)
    /// → EKReminder priority (0=none, 9=low, 5=medium, 1=high).
    public static func toApple(_ fh: Int) -> Int {
        switch fh {
        case 0: return 0
        case 1: return 9
        case 2: return 5
        case 3: return 1
        default: return 0
        }
    }

    /// EKReminder priority (any of 0–9) → FamilyHub priority (0–3).
    /// Ranges follow Apple's bucketing: 1–3 = high, 4–6 = medium, 7–9 = low.
    public static func fromApple(_ ek: Int) -> Int {
        switch ek {
        case 0: return 0
        case 1...3: return 3
        case 4...6: return 2
        case 7...9: return 1
        default: return 0
        }
    }
}
```

- [ ] **Step 4: Run tests — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Translation/PriorityMapper.swift Tests/RemsyncCoreTests/PriorityMapperTests.swift
git commit -m "feat(translation): PriorityMapper between FamilyHub and EKReminder"
```

---

## Task 11: SnapshotHasher

**Files:**
- Create: `Sources/RemsyncCore/Translation/SnapshotHasher.swift`
- Create: `Tests/RemsyncCoreTests/SnapshotHasherTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
import Foundation
@testable import RemsyncCore

@Test func sameInputsGiveSameHash() {
    let a = SnapshotHasher.hash(["title": "Buy milk", "priority": "2"])
    let b = SnapshotHasher.hash(["priority": "2", "title": "Buy milk"]) // order swapped
    #expect(a == b)
}

@Test func differentInputsGiveDifferentHashes() {
    let a = SnapshotHasher.hash(["title": "Buy milk"])
    let b = SnapshotHasher.hash(["title": "Buy bread"])
    #expect(a != b)
}

@Test func nilAndAbsentTreatedSame() {
    let a = SnapshotHasher.hash(["title": "x", "notes": nil])
    let b = SnapshotHasher.hash(["title": "x"])
    #expect(a == b)
}

@Test func hashIsHex64Chars() {
    let h = SnapshotHasher.hash(["x": "y"])
    #expect(h.count == 64)
    #expect(h.allSatisfy { "0123456789abcdef".contains($0) })
}
```

- [ ] **Step 2: Run tests — expect failure**

Run: `swift test`
Expected: `SnapshotHasher` not found.

- [ ] **Step 3: Implement `SnapshotHasher.swift`**

```swift
import Foundation
import CryptoKit

public enum SnapshotHasher {
    /// Deterministic, order-independent hash of a string→optional-string map.
    /// Nil values are treated as absent (so absent vs explicit-nil hash the same).
    public static func hash(_ fields: [String: String?]) -> String {
        let pairs = fields
            .compactMap { (k, v) -> (String, String)? in
                guard let v = v else { return nil }
                return (k, v)
            }
            .sorted { $0.0 < $1.0 }
        let serialized = pairs.map { "\($0.0)=\($0.1)" }.joined(separator: "\n")
        let digest = SHA256.hash(data: Data(serialized.utf8))
        return digest.map { String(format: "%02x", $0) }.joined()
    }

    /// Stable representation of a Date for hashing — uses ISO-8601.
    public static func encode(_ date: Date?) -> String? {
        guard let date = date else { return nil }
        return ISO8601DateFormatter().string(from: date)
    }

    /// Stable representation of a Bool — "1" or "0".
    public static func encode(_ flag: Bool) -> String {
        flag ? "1" : "0"
    }

    /// Stable representation of an Int — base-10.
    public static func encode(_ n: Int) -> String { String(n) }
}
```

- [ ] **Step 4: Run tests — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Translation/SnapshotHasher.swift Tests/RemsyncCoreTests/SnapshotHasherTests.swift
git commit -m "feat(translation): SnapshotHasher for order-independent SHA-256 hashes"
```

---

## Task 12: FieldMapper (Apple ↔ FH translation, no recurrence/tags)

**Files:**
- Create: `Sources/RemsyncCore/Models/ReminderDraft.swift`
- Create: `Sources/RemsyncCore/Translation/FieldMapper.swift`
- Create: `Tests/RemsyncCoreTests/FieldMapperTests.swift`

- [ ] **Step 1: Implement `ReminderDraft.swift` first** (no test — pure data)

```swift
import Foundation

/// EventKit-agnostic representation of the writable state of a reminder.
/// Used by FieldMapper to communicate between sync logic and adapters.
public struct ReminderDraft: Equatable, Sendable {
    public var title: String
    public var notes: String?
    public var dueDate: Date?
    public var dueIncludesTime: Bool
    public var priority: Int           // 0–9 EK scale
    public var isCompleted: Bool
    public var completionDate: Date?

    public init(
        title: String,
        notes: String? = nil,
        dueDate: Date? = nil,
        dueIncludesTime: Bool = false,
        priority: Int = 0,
        isCompleted: Bool = false,
        completionDate: Date? = nil
    ) {
        self.title = title
        self.notes = notes
        self.dueDate = dueDate
        self.dueIncludesTime = dueIncludesTime
        self.priority = priority
        self.isCompleted = isCompleted
        self.completionDate = completionDate
    }
}
```

- [ ] **Step 2: Write the test**

```swift
import Testing
import Foundation
@testable import RemsyncCore

@Test func translatesFHTaskToReminderDraft() {
    let due = ISO8601DateFormatter().date(from: "2026-05-20T18:00:00Z")!
    let task = FHTask(
        id: 1, listId: 1, assigneeId: nil,
        title: "Buy milk", notes: "2%",
        dueAt: due, dueHasTime: true,
        rrule: nil, recurFromCompletion: false,
        priority: 2,
        completedAt: nil, completedBy: nil,
        sortOrder: 0,
        createdAt: due, updatedAt: due
    )
    let draft = FieldMapper.draftFor(fhTask: task)
    #expect(draft.title == "Buy milk")
    #expect(draft.notes == "2%")
    #expect(draft.dueDate == due)
    #expect(draft.dueIncludesTime == true)
    #expect(draft.priority == 5)           // FH 2 → EK 5
    #expect(draft.isCompleted == false)
}

@Test func translatesReminderDraftToFHDraft() {
    let due = Date()
    let draft = ReminderDraft(
        title: "Walk dog", notes: nil,
        dueDate: due, dueIncludesTime: false,
        priority: 1, isCompleted: false, completionDate: nil
    )
    let fhDraft = FieldMapper.fhDraftFor(reminder: draft, inFHListID: 7)
    #expect(fhDraft.listId == 7)
    #expect(fhDraft.title == "Walk dog")
    #expect(fhDraft.priority == 3)         // EK 1 → FH 3 (high)
    #expect(fhDraft.dueAt == due)
    #expect(fhDraft.dueHasTime == false)
}

@Test func patchOmitsUnchangedFields() {
    let due = Date()
    let original = FHTask(
        id: 1, listId: 1, assigneeId: nil,
        title: "T", notes: "N",
        dueAt: due, dueHasTime: false,
        rrule: nil, recurFromCompletion: false,
        priority: 0,
        completedAt: nil, completedBy: nil,
        sortOrder: 0, createdAt: due, updatedAt: due
    )
    let edited = ReminderDraft(
        title: "T",                  // unchanged
        notes: "N",                  // unchanged
        dueDate: due, dueIncludesTime: false,
        priority: 0,                  // unchanged
        isCompleted: false, completionDate: nil
    )
    let patch = FieldMapper.fhPatchFor(reminder: edited, against: original)
    #expect(patch.title == nil)
    #expect(patch.notes == nil)
    #expect(patch.priority == nil)
}

@Test func patchIncludesChangedFields() {
    let due = Date()
    let original = FHTask(
        id: 1, listId: 1, assigneeId: nil,
        title: "Old", notes: "N",
        dueAt: due, dueHasTime: false,
        rrule: nil, recurFromCompletion: false,
        priority: 0,
        completedAt: nil, completedBy: nil,
        sortOrder: 0, createdAt: due, updatedAt: due
    )
    let edited = ReminderDraft(
        title: "New",                 // changed
        notes: "N",
        dueDate: due, dueIncludesTime: false,
        priority: 0,
        isCompleted: false, completionDate: nil
    )
    let patch = FieldMapper.fhPatchFor(reminder: edited, against: original)
    #expect(patch.title == "New")
    #expect(patch.notes == nil)
}
```

- [ ] **Step 3: Run tests — expect failure**

Run: `swift test`
Expected: `FieldMapper` not found.

- [ ] **Step 4: Implement `FieldMapper.swift`**

```swift
import Foundation

public enum FieldMapper {
    /// Build a `ReminderDraft` representing an FHTask's current state.
    /// Used when creating/updating an Apple reminder from FH side.
    public static func draftFor(fhTask: FHTask) -> ReminderDraft {
        ReminderDraft(
            title: fhTask.title,
            notes: fhTask.notes,
            dueDate: fhTask.dueAt,
            dueIncludesTime: fhTask.dueHasTime,
            priority: PriorityMapper.toApple(fhTask.priority),
            isCompleted: fhTask.completedAt != nil,
            completionDate: fhTask.completedAt
        )
    }

    /// Build an FHTaskDraft from an Apple-side reminder draft for creating a new FH task.
    public static func fhDraftFor(reminder: ReminderDraft, inFHListID listID: Int) -> FHTaskDraft {
        FHTaskDraft(
            listId: listID,
            title: reminder.title,
            assigneeId: nil,
            notes: reminder.notes,
            dueAt: reminder.dueDate,
            dueHasTime: reminder.dueIncludesTime,
            rrule: nil,
            recurFromCompletion: false,
            priority: PriorityMapper.fromApple(reminder.priority),
            sortOrder: 0,
            tagIds: nil
        )
    }

    /// Build an FHTaskPatch reflecting changes from `original` (current FH state)
    /// to `reminder` (Apple-side wished state). Unchanged fields are omitted.
    /// Always sends `listId` explicitly when ANY field changes, to disable
    /// FamilyHub's auto-routing-on-assignee. We never touch assigneeId.
    public static func fhPatchFor(reminder: ReminderDraft, against original: FHTask) -> FHTaskPatch {
        var patch = FHTaskPatch()
        if reminder.title != original.title { patch.title = reminder.title }
        if reminder.notes != original.notes {
            patch.notes = reminder.notes.map { .value($0) } ?? .null
        }
        if reminder.dueDate != original.dueAt {
            patch.dueAt = reminder.dueDate.map { .value($0) } ?? .null
        }
        if reminder.dueIncludesTime != original.dueHasTime {
            patch.dueHasTime = reminder.dueIncludesTime
        }
        let newPriority = PriorityMapper.fromApple(reminder.priority)
        if newPriority != original.priority { patch.priority = newPriority }
        // Always set listId on any PATCH to prevent auto-routing.
        if patch != FHTaskPatch() {
            patch.listId = original.listId
        }
        return patch
    }

    /// Compute per-field hashes for change detection.
    public static func fhSnapshotHashes(for task: FHTask) -> SnapshotFields {
        SnapshotFields(
            title:     SnapshotHasher.hash(["v": task.title]),
            notes:     SnapshotHasher.hash(["v": task.notes]),
            dueAt:     SnapshotHasher.hash([
                "date": SnapshotHasher.encode(task.dueAt),
                "hasTime": SnapshotHasher.encode(task.dueHasTime)
            ]),
            priority:  SnapshotHasher.hash(["v": SnapshotHasher.encode(task.priority)]),
            completed: SnapshotHasher.hash(["v": SnapshotHasher.encode(task.completedAt != nil)])
        )
    }

    public static func appleSnapshotHashes(for draft: ReminderDraft) -> SnapshotFields {
        SnapshotFields(
            title:     SnapshotHasher.hash(["v": draft.title]),
            notes:     SnapshotHasher.hash(["v": draft.notes]),
            dueAt:     SnapshotHasher.hash([
                "date": SnapshotHasher.encode(draft.dueDate),
                "hasTime": SnapshotHasher.encode(draft.dueIncludesTime)
            ]),
            priority:  SnapshotHasher.hash(["v": SnapshotHasher.encode(PriorityMapper.fromApple(draft.priority))]),
            completed: SnapshotHasher.hash(["v": SnapshotHasher.encode(draft.isCompleted)])
        )
    }

    public struct SnapshotFields: Equatable, Sendable {
        public let title: String
        public let notes: String
        public let dueAt: String
        public let priority: String
        public let completed: String

        /// Combined hash for a whole-record check.
        public var combined: String {
            SnapshotHasher.hash([
                "title": title, "notes": notes, "dueAt": dueAt,
                "priority": priority, "completed": completed
            ])
        }
    }
}
```

- [ ] **Step 5: Run tests — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 6: Commit**

```bash
git add Sources/RemsyncCore/Models/ReminderDraft.swift Sources/RemsyncCore/Translation/FieldMapper.swift Tests/RemsyncCoreTests/FieldMapperTests.swift
git commit -m "feat(translation): FieldMapper + ReminderDraft for FH/Apple translation"
```

---

## Task 13: ConflictResolver

**Files:**
- Create: `Sources/RemsyncCore/Sync/ConflictResolver.swift`
- Create: `Tests/RemsyncCoreTests/ConflictResolverTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
@testable import RemsyncCore

@Test func neitherChangedReturnsNoOp() {
    let r = ConflictResolver.resolve(
        appleValue: "a", appleChanged: false,
        familyhubValue: "fh", familyhubChanged: false)
    #expect(r == .noChange)
}

@Test func onlyAppleChangedPushesToFH() {
    let r = ConflictResolver.resolve(
        appleValue: "new", appleChanged: true,
        familyhubValue: "old", familyhubChanged: false)
    #expect(r == .applyToFamilyhub(value: "new"))
}

@Test func onlyFHChangedPushesToApple() {
    let r = ConflictResolver.resolve(
        appleValue: "old", appleChanged: false,
        familyhubValue: "new", familyhubChanged: true)
    #expect(r == .applyToApple(value: "new"))
}

@Test func bothChangedFavorsFamilyhub() {
    let r = ConflictResolver.resolve(
        appleValue: "apple-new", appleChanged: true,
        familyhubValue: "fh-new", familyhubChanged: true)
    #expect(r == .applyToApple(value: "fh-new"))
}
```

- [ ] **Step 2: Run tests — expect failure**

Run: `swift test`
Expected: `ConflictResolver` not found.

- [ ] **Step 3: Implement `ConflictResolver.swift`**

```swift
public enum ConflictResolution<T: Equatable & Sendable>: Equatable, Sendable {
    case noChange
    case applyToFamilyhub(value: T)
    case applyToApple(value: T)
}

public enum ConflictResolver {
    /// Per-field reconciliation. FamilyHub wins when both changed.
    public static func resolve<T: Equatable & Sendable>(
        appleValue: T,
        appleChanged: Bool,
        familyhubValue: T,
        familyhubChanged: Bool
    ) -> ConflictResolution<T> {
        switch (appleChanged, familyhubChanged) {
        case (false, false): return .noChange
        case (true,  false): return .applyToFamilyhub(value: appleValue)
        case (false, true):  return .applyToApple(value: familyhubValue)
        case (true,  true):  return .applyToApple(value: familyhubValue)  // FH wins
        }
    }
}
```

- [ ] **Step 4: Run tests — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Sync/ConflictResolver.swift Tests/RemsyncCoreTests/ConflictResolverTests.swift
git commit -m "feat(sync): ConflictResolver — per-field, FamilyHub wins on contested"
```

---

## Task 14: RemindersClient protocol and MockRemindersClient

**Files:**
- Create: `Sources/RemsyncCore/Adapters/RemindersClient.swift`
- Create: `Sources/RemsyncCore/Adapters/MockRemindersClient.swift`
- Create: `Tests/RemsyncCoreTests/MockRemindersClientTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
import Foundation
@testable import RemsyncCore

@Test func mockSupportsCreateAndFetch() async throws {
    let mock = MockRemindersClient()
    let cal = MockCalendar(id: "cal-1", title: "Chores")
    mock.installedCalendars = [cal]
    let id = try await mock.create(
        inCalendarID: "cal-1",
        draft: ReminderDraft(title: "Walk dog")
    )
    let all = try await mock.reminders(inCalendarID: "cal-1", includeCompleted: false)
    #expect(all.count == 1)
    #expect(all.first?.id == id)
    #expect(all.first?.draft.title == "Walk dog")
}

@Test func mockSupportsUpdateAndComplete() async throws {
    let mock = MockRemindersClient()
    mock.installedCalendars = [MockCalendar(id: "c", title: "C")]
    let id = try await mock.create(
        inCalendarID: "c",
        draft: ReminderDraft(title: "Old"))
    try await mock.update(id: id, with: ReminderDraft(title: "New"))
    try await mock.setCompleted(id: id, completed: true, date: Date())
    let all = try await mock.reminders(inCalendarID: "c", includeCompleted: true)
    #expect(all.first?.draft.title == "New")
    #expect(all.first?.draft.isCompleted == true)
}

@Test func mockExcludesCompletedWhenNotRequested() async throws {
    let mock = MockRemindersClient()
    mock.installedCalendars = [MockCalendar(id: "c", title: "C")]
    let id = try await mock.create(inCalendarID: "c", draft: ReminderDraft(title: "T"))
    try await mock.setCompleted(id: id, completed: true, date: Date())
    let open = try await mock.reminders(inCalendarID: "c", includeCompleted: false)
    let all  = try await mock.reminders(inCalendarID: "c", includeCompleted: true)
    #expect(open.count == 0)
    #expect(all.count == 1)
}
```

- [ ] **Step 2: Run tests — expect failure**

Run: `swift test`
Expected: `RemindersClient`/`MockRemindersClient` not found.

- [ ] **Step 3: Implement `RemindersClient.swift`**

```swift
import Foundation

/// EventKit-agnostic models so non-EventKit code never imports EventKit.
public struct ReminderCalendar: Equatable, Sendable {
    public let id: String
    public let title: String
    public init(id: String, title: String) { self.id = id; self.title = title }
}

public struct Reminder: Equatable, Sendable {
    public let id: String
    public let calendarID: String
    public let draft: ReminderDraft
    public init(id: String, calendarID: String, draft: ReminderDraft) {
        self.id = id; self.calendarID = calendarID; self.draft = draft
    }
}

public enum ReminderAuthorizationStatus: Sendable {
    case notDetermined, denied, authorized
}

/// Async, sendable, fully mockable surface over EventKit reminders.
/// Methods reference items by stable identifiers (strings) — never by EKReminder objects.
public protocol RemindersClient: Sendable {
    func requestAccess() async throws -> ReminderAuthorizationStatus
    func calendars() async throws -> [ReminderCalendar]
    func reminders(inCalendarID: String, includeCompleted: Bool) async throws -> [Reminder]
    func reminder(id: String) async throws -> Reminder?
    @discardableResult
    func create(inCalendarID: String, draft: ReminderDraft) async throws -> String
    func update(id: String, with draft: ReminderDraft) async throws
    func setCompleted(id: String, completed: Bool, date: Date?) async throws
    func delete(id: String) async throws
}

/// Convenience used by the mock.
public struct MockCalendar: Sendable {
    public let id: String
    public let title: String
    public init(id: String, title: String) { self.id = id; self.title = title }
}
```

- [ ] **Step 4: Implement `MockRemindersClient.swift`**

```swift
import Foundation

public final class MockRemindersClient: RemindersClient, @unchecked Sendable {
    private let lock = NSLock()
    public var installedCalendars: [MockCalendar] = []
    public var authStatus: ReminderAuthorizationStatus = .authorized
    private var store: [String: Reminder] = [:]

    public init() {}

    public func requestAccess() async throws -> ReminderAuthorizationStatus { authStatus }

    public func calendars() async throws -> [ReminderCalendar] {
        installedCalendars.map { ReminderCalendar(id: $0.id, title: $0.title) }
    }

    public func reminders(inCalendarID id: String, includeCompleted: Bool) async throws -> [Reminder] {
        lock.lock(); defer { lock.unlock() }
        return store.values
            .filter { $0.calendarID == id }
            .filter { includeCompleted || !$0.draft.isCompleted }
    }

    public func reminder(id: String) async throws -> Reminder? {
        lock.lock(); defer { lock.unlock() }
        return store[id]
    }

    @discardableResult
    public func create(inCalendarID calID: String, draft: ReminderDraft) async throws -> String {
        lock.lock(); defer { lock.unlock() }
        let id = UUID().uuidString
        store[id] = Reminder(id: id, calendarID: calID, draft: draft)
        return id
    }

    public func update(id: String, with draft: ReminderDraft) async throws {
        lock.lock(); defer { lock.unlock() }
        guard let existing = store[id] else { return }
        store[id] = Reminder(id: id, calendarID: existing.calendarID, draft: draft)
    }

    public func setCompleted(id: String, completed: Bool, date: Date?) async throws {
        lock.lock(); defer { lock.unlock() }
        guard let existing = store[id] else { return }
        var newDraft = existing.draft
        newDraft.isCompleted = completed
        newDraft.completionDate = completed ? (date ?? Date()) : nil
        store[id] = Reminder(id: id, calendarID: existing.calendarID, draft: newDraft)
    }

    public func delete(id: String) async throws {
        lock.lock(); defer { lock.unlock() }
        store.removeValue(forKey: id)
    }
}
```

- [ ] **Step 5: Run tests — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 6: Commit**

```bash
git add Sources/RemsyncCore/Adapters/RemindersClient.swift Sources/RemsyncCore/Adapters/MockRemindersClient.swift Tests/RemsyncCoreTests/MockRemindersClientTests.swift
git commit -m "feat(adapters): RemindersClient protocol + in-memory MockRemindersClient"
```

---

## Task 15: EventKitRemindersClient (real impl)

**Files:**
- Create: `Sources/RemsyncCore/Adapters/EventKitRemindersClient.swift`

No new tests — this is integration code exercised manually.

- [ ] **Step 1: Implement `EventKitRemindersClient.swift`**

```swift
import Foundation
import EventKit

/// Real EventKit-backed RemindersClient.
public final class EventKitRemindersClient: RemindersClient, @unchecked Sendable {
    private let store = EKEventStore()

    public init() {}

    public func requestAccess() async throws -> ReminderAuthorizationStatus {
        let granted: Bool
        if #available(macOS 14.0, *) {
            granted = (try? await store.requestFullAccessToReminders()) ?? false
        } else {
            granted = await withCheckedContinuation { cont in
                store.requestAccess(to: .reminder) { ok, _ in cont.resume(returning: ok) }
            }
        }
        let status = EKEventStore.authorizationStatus(for: .reminder)
        switch (granted, status) {
        case (true, _):                       return .authorized
        case (false, .notDetermined):         return .notDetermined
        default:                              return .denied
        }
    }

    public func calendars() async throws -> [ReminderCalendar] {
        let cals = store.calendars(for: .reminder)
        return cals.map { ReminderCalendar(id: $0.calendarIdentifier, title: $0.title) }
    }

    public func reminders(inCalendarID calID: String, includeCompleted: Bool) async throws -> [Reminder] {
        guard let cal = store.calendars(for: .reminder).first(where: { $0.calendarIdentifier == calID }) else {
            return []
        }
        let predicate: NSPredicate = includeCompleted
            ? store.predicateForReminders(in: [cal])
            : store.predicateForIncompleteReminders(withDueDateStarting: nil, ending: nil, calendars: [cal])
        let ekItems: [EKReminder] = await withCheckedContinuation { cont in
            store.fetchReminders(matching: predicate) { items in cont.resume(returning: items ?? []) }
        }
        return ekItems.map { Self.toReminder($0) }
    }

    public func reminder(id: String) async throws -> Reminder? {
        guard let item = store.calendarItem(withIdentifier: id) as? EKReminder else { return nil }
        return Self.toReminder(item)
    }

    @discardableResult
    public func create(inCalendarID calID: String, draft: ReminderDraft) async throws -> String {
        guard let cal = store.calendars(for: .reminder).first(where: { $0.calendarIdentifier == calID }) else {
            throw RemsyncError.eventKitFailure(reason: "calendar \(calID) not found")
        }
        let item = EKReminder(eventStore: store)
        item.calendar = cal
        Self.apply(draft: draft, to: item)
        do { try store.save(item, commit: true) }
        catch { throw RemsyncError.eventKitFailure(reason: "save failed: \(error)") }
        return item.calendarItemIdentifier
    }

    public func update(id: String, with draft: ReminderDraft) async throws {
        guard let item = store.calendarItem(withIdentifier: id) as? EKReminder else {
            throw RemsyncError.eventKitFailure(reason: "reminder \(id) not found")
        }
        Self.apply(draft: draft, to: item)
        do { try store.save(item, commit: true) }
        catch { throw RemsyncError.eventKitFailure(reason: "update failed: \(error)") }
    }

    public func setCompleted(id: String, completed: Bool, date: Date?) async throws {
        guard let item = store.calendarItem(withIdentifier: id) as? EKReminder else {
            throw RemsyncError.eventKitFailure(reason: "reminder \(id) not found")
        }
        item.isCompleted = completed
        item.completionDate = completed ? (date ?? Date()) : nil
        do { try store.save(item, commit: true) }
        catch { throw RemsyncError.eventKitFailure(reason: "completion save failed: \(error)") }
    }

    public func delete(id: String) async throws {
        guard let item = store.calendarItem(withIdentifier: id) as? EKReminder else {
            throw RemsyncError.eventKitFailure(reason: "reminder \(id) not found")
        }
        do { try store.remove(item, commit: true) }
        catch { throw RemsyncError.eventKitFailure(reason: "delete failed: \(error)") }
    }

    // MARK: - Helpers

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
        return Reminder(
            id: item.calendarItemIdentifier,
            calendarID: item.calendar.calendarIdentifier,
            draft: draft
        )
    }

    private static func apply(draft: ReminderDraft, to item: EKReminder) {
        item.title = draft.title
        item.notes = draft.notes
        item.priority = draft.priority
        item.isCompleted = draft.isCompleted
        item.completionDate = draft.completionDate
        if let due = draft.dueDate {
            let cal = Calendar.current
            if draft.dueIncludesTime {
                item.dueDateComponents = cal.dateComponents(
                    [.year, .month, .day, .hour, .minute], from: due)
            } else {
                item.dueDateComponents = cal.dateComponents(
                    [.year, .month, .day], from: due)
            }
        } else {
            item.dueDateComponents = nil
        }
    }
}
```

- [ ] **Step 2: Verify it compiles**

Run: `swift build`
Expected: Compiles successfully.

- [ ] **Step 3: Commit**

```bash
git add Sources/RemsyncCore/Adapters/EventKitRemindersClient.swift
git commit -m "feat(adapters): EventKitRemindersClient — EKEventStore-backed implementation"
```

---

## Task 16: FamilyHubClient protocol + URLSession plumbing

**Files:**
- Create: `Sources/RemsyncCore/Adapters/FamilyHubClient.swift`
- Create: `Sources/RemsyncCore/Adapters/FamilyHubHTTPClient.swift`
- Create: `Tests/RemsyncCoreTests/FamilyHubHTTPClientTests.swift`

- [ ] **Step 1: Implement `FamilyHubClient.swift`** (protocols, no test yet)

```swift
import Foundation

public enum FHCompleteAction: String, Codable, Sendable {
    case complete, uncomplete
}

public enum FHSkipResult: Sendable {
    case advanced(FHTask)
    case seriesDeleted
}

public protocol FHTaskAPI: Sendable {
    func list(listID: Int?, includeCompleted: Bool) async throws -> [FHTask]
    func create(_ draft: FHTaskDraft) async throws -> FHTask
    func update(id: Int, patch: FHTaskPatch) async throws -> FHTask
    func delete(id: Int) async throws
    func complete(id: Int, action: FHCompleteAction, completedBy: Int?) async throws -> FHTask
    func skip(id: Int) async throws -> FHSkipResult
}

public protocol FHListAPI: Sendable {
    func list() async throws -> [FHList]
}

public protocol FamilyHubClient: Sendable {
    var tasks: FHTaskAPI { get }
    var lists: FHListAPI { get }
}
```

- [ ] **Step 2: Write the test for `FamilyHubHTTPClient`**

```swift
import Testing
import Foundation
@testable import RemsyncCore

@Test func listTasksSendsBearerHeader() async throws {
    let stub = StubURLProtocolStorage.shared
    stub.handler = { req in
        let auth = req.value(forHTTPHeaderField: "Authorization")
        #expect(auth == "Bearer fh_testtoken")
        let body = """
        [{"id":1,"listId":1,"assigneeId":null,"title":"T",
          "notes":null,"dueAt":null,"dueHasTime":false,
          "rrule":null,"recurFromCompletion":false,
          "priority":0,"completedAt":null,"completedBy":null,
          "sortOrder":0,"createdAt":"2026-05-19T00:00:00Z",
          "updatedAt":"2026-05-19T00:00:00Z"}]
        """.data(using: .utf8)!
        let response = HTTPURLResponse(url: req.url!, statusCode: 200,
            httpVersion: nil, headerFields: nil)!
        return (response, body)
    }
    let client = makeStubbedClient(token: "fh_testtoken")
    let result = try await client.tasks.list(listID: nil, includeCompleted: false)
    #expect(result.count == 1)
    #expect(result.first?.id == 1)
}

@Test func receives401ThrowsUnauthorized() async throws {
    StubURLProtocolStorage.shared.handler = { req in
        let r = HTTPURLResponse(url: req.url!, statusCode: 401, httpVersion: nil, headerFields: nil)!
        return (r, "{\"message\":\"unauthorized\",\"error\":\"unauthorized\"}".data(using: .utf8)!)
    }
    let client = makeStubbedClient(token: "fh_bad")
    do {
        _ = try await client.tasks.list(listID: nil, includeCompleted: false)
        Issue.record("expected throw")
    } catch let err as RemsyncError {
        #expect(err == .unauthorized)
    }
}

@Test func createTasksSendsJSONBody() async throws {
    StubURLProtocolStorage.shared.handler = { req in
        #expect(req.httpMethod == "POST")
        // URLSession + URLProtocol moves the body to httpBodyStream;
        // read it back synchronously.
        let body = req.bodyData()
        let json = try! JSONSerialization.jsonObject(with: body!) as! [String: Any]
        #expect(json["title"] as? String == "New Task")
        let respBody = """
        {"id":99,"listId":1,"assigneeId":null,"title":"New Task",
         "notes":null,"dueAt":null,"dueHasTime":false,"rrule":null,
         "recurFromCompletion":false,"priority":0,"completedAt":null,
         "completedBy":null,"sortOrder":0,"createdAt":"2026-05-19T00:00:00Z",
         "updatedAt":"2026-05-19T00:00:00Z"}
        """.data(using: .utf8)!
        let r = HTTPURLResponse(url: req.url!, statusCode: 201, httpVersion: nil, headerFields: nil)!
        return (r, respBody)
    }
    let client = makeStubbedClient(token: "fh_t")
    let draft = FHTaskDraft(
        listId: 1, title: "New Task", assigneeId: nil, notes: nil,
        dueAt: nil, dueHasTime: false, rrule: nil, recurFromCompletion: false,
        priority: 0, sortOrder: 0, tagIds: nil)
    let task = try await client.tasks.create(draft)
    #expect(task.id == 99)
}

// MARK: - Stub infrastructure

private func makeStubbedClient(token: String) -> FamilyHubHTTPClient {
    let cfg = URLSessionConfiguration.ephemeral
    cfg.protocolClasses = [StubURLProtocol.self]
    let session = URLSession(configuration: cfg)
    return FamilyHubHTTPClient(
        baseURL: URL(string: "https://fh.test")!,
        tokenProvider: { token },
        session: session
    )
}

final class StubURLProtocolStorage: @unchecked Sendable {
    static let shared = StubURLProtocolStorage()
    var handler: (@Sendable (URLRequest) -> (HTTPURLResponse, Data))?
}

final class StubURLProtocol: URLProtocol {
    override class func canInit(with request: URLRequest) -> Bool { true }
    override class func canonicalRequest(for request: URLRequest) -> URLRequest { request }
    override func startLoading() {
        guard let handler = StubURLProtocolStorage.shared.handler else {
            client?.urlProtocol(self, didFailWithError: URLError(.unknown))
            return
        }
        let (resp, data) = handler(request)
        client?.urlProtocol(self, didReceive: resp, cacheStoragePolicy: .notAllowed)
        client?.urlProtocol(self, didLoad: data)
        client?.urlProtocolDidFinishLoading(self)
    }
    override func stopLoading() {}
}

extension URLRequest {
    func bodyData() -> Data? {
        if let d = httpBody { return d }
        guard let stream = httpBodyStream else { return nil }
        stream.open()
        defer { stream.close() }
        var data = Data()
        let bufSize = 4096
        let buf = UnsafeMutablePointer<UInt8>.allocate(capacity: bufSize)
        defer { buf.deallocate() }
        while stream.hasBytesAvailable {
            let read = stream.read(buf, maxLength: bufSize)
            if read <= 0 { break }
            data.append(buf, count: read)
        }
        return data
    }
}
```

- [ ] **Step 3: Run tests — expect failure**

Run: `swift test`
Expected: `FamilyHubHTTPClient` not found.

- [ ] **Step 4: Implement `FamilyHubHTTPClient.swift`**

```swift
import Foundation

public final class FamilyHubHTTPClient: FamilyHubClient, Sendable {
    public let tasks: FHTaskAPI
    public let lists: FHListAPI

    public init(
        baseURL: URL,
        tokenProvider: @escaping @Sendable () -> String?,
        session: URLSession = .shared
    ) {
        let core = HTTPCore(baseURL: baseURL, tokenProvider: tokenProvider, session: session)
        self.tasks = TaskAPIImpl(core: core)
        self.lists = ListAPIImpl(core: core)
    }
}

/// Internal HTTP machinery shared by all sub-API implementations.
final class HTTPCore: Sendable {
    let baseURL: URL
    let tokenProvider: @Sendable () -> String?
    let session: URLSession

    init(baseURL: URL, tokenProvider: @escaping @Sendable () -> String?, session: URLSession) {
        self.baseURL = baseURL; self.tokenProvider = tokenProvider; self.session = session
    }

    func request<Body: Encodable, Response: Decodable>(
        method: String, path: String, query: [URLQueryItem] = [], body: Body?
    ) async throws -> Response {
        let data = try await rawRequest(method: method, path: path, query: query, body: body)
        let decoder = JSONDecoder()
        decoder.dateDecodingStrategy = .iso8601
        do { return try decoder.decode(Response.self, from: data) }
        catch { throw RemsyncError.familyhubTransport(underlying: "decode failed: \(error)") }
    }

    func requestVoid<Body: Encodable>(
        method: String, path: String, query: [URLQueryItem] = [], body: Body?
    ) async throws {
        _ = try await rawRequest(method: method, path: path, query: query, body: body)
    }

    /// Internal but reachable from same-module sub-API classes. Returns raw
    /// response body so callers can decode flexibly (e.g., the skip endpoint
    /// whose response shape varies).
    func rawRequest<Body: Encodable>(
        method: String, path: String, query: [URLQueryItem] = [], body: Body?
    ) async throws -> Data {
        var components = URLComponents(url: baseURL.appendingPathComponent(path),
                                       resolvingAgainstBaseURL: false)!
        if !query.isEmpty { components.queryItems = query }
        var req = URLRequest(url: components.url!)
        req.httpMethod = method
        req.setValue("application/json", forHTTPHeaderField: "Content-Type")
        if let token = tokenProvider() {
            req.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
        }
        if let body = body {
            let encoder = JSONEncoder()
            encoder.dateEncodingStrategy = .iso8601
            req.httpBody = try encoder.encode(body)
        }
        let data: Data
        let response: URLResponse
        do { (data, response) = try await session.data(for: req) }
        catch { throw RemsyncError.familyhubTransport(underlying: error.localizedDescription) }
        guard let http = response as? HTTPURLResponse else {
            throw RemsyncError.familyhubTransport(underlying: "non-HTTP response")
        }
        if http.statusCode == 401 { throw RemsyncError.unauthorized }
        if !(200..<300).contains(http.statusCode) {
            let message = (try? JSONSerialization.jsonObject(with: data) as? [String: Any])?["message"] as? String
            throw RemsyncError.familyhubHTTP(status: http.statusCode, message: message)
        }
        return data
    }
}

/// Empty body type for Encodable generic resolution.
struct NoBody: Encodable {}

final class TaskAPIImpl: FHTaskAPI {
    private let core: HTTPCore
    init(core: HTTPCore) { self.core = core }

    func list(listID: Int?, includeCompleted: Bool) async throws -> [FHTask] {
        var q: [URLQueryItem] = [.init(name: "includeCompleted", value: includeCompleted ? "true" : "false")]
        if let id = listID { q.append(.init(name: "listId", value: String(id))) }
        return try await core.request(method: "GET", path: "/api/tasks", query: q, body: Optional<NoBody>.none)
    }

    func create(_ draft: FHTaskDraft) async throws -> FHTask {
        try await core.request(method: "POST", path: "/api/tasks", body: draft)
    }

    func update(id: Int, patch: FHTaskPatch) async throws -> FHTask {
        try await core.request(method: "PATCH", path: "/api/tasks/\(id)", body: patch)
    }

    func delete(id: Int) async throws {
        try await core.requestVoid(method: "DELETE", path: "/api/tasks/\(id)", body: Optional<NoBody>.none)
    }

    func complete(id: Int, action: FHCompleteAction, completedBy: Int?) async throws -> FHTask {
        struct Body: Encodable {
            let action: FHCompleteAction
            let completedById: Int?
        }
        return try await core.request(method: "POST", path: "/api/tasks/\(id)/complete",
                                       body: Body(action: action, completedById: completedBy))
    }

    func skip(id: Int) async throws -> FHSkipResult {
        struct DeletedResponse: Decodable { let deleted: Bool }
        // The actual API returns either a Task object OR `{ "deleted": true }`.
        // Decode flexibly: try Task first, fall back to deleted shape.
        let data = try await core.rawRequest(method: "POST",
                                              path: "/api/tasks/\(id)/skip",
                                              body: Optional<NoBody>.none)
        let decoder = JSONDecoder()
        decoder.dateDecodingStrategy = .iso8601
        if let task = try? decoder.decode(FHTask.self, from: data) {
            return .advanced(task)
        }
        if let obj = try? decoder.decode(DeletedResponse.self, from: data), obj.deleted {
            return .seriesDeleted
        }
        throw RemsyncError.familyhubTransport(underlying: "skip: unknown response shape")
    }
}

final class ListAPIImpl: FHListAPI {
    private let core: HTTPCore
    init(core: HTTPCore) { self.core = core }

    func list() async throws -> [FHList] {
        try await core.request(method: "GET", path: "/api/lists", body: Optional<NoBody>.none)
    }
}
```

- [ ] **Step 5: Run tests — expect pass**

Run: `swift test`
Expected: All FH HTTP tests pass.

- [ ] **Step 6: Commit**

```bash
git add Sources/RemsyncCore/Adapters/FamilyHubClient.swift Sources/RemsyncCore/Adapters/FamilyHubHTTPClient.swift Tests/RemsyncCoreTests/FamilyHubHTTPClientTests.swift
git commit -m "feat(adapters): FamilyHubClient protocol + URLSession HTTP impl (tasks/lists)"
```

---

## Task 17: ItemHandler protocol and identity classification

**Files:**
- Create: `Sources/RemsyncCore/Sync/ItemHandler.swift`

No tests — pure type definitions exercised by handler tests.

- [ ] **Step 1: Implement `ItemHandler.swift`**

```swift
import Foundation

/// Identity case from the 8-case matrix in spec §6.3.
public enum IdentityCase: Sendable, Equatable {
    case newOnApple                // (✓, ✗, ✗)
    case newOnFamilyhub            // (✗, ✓, ✗)
    case bothNoMapping             // (✓, ✓, ✗) — surface to UI
    case normalSync                // (✓, ✓, ✓)
    case familyhubDeleted          // (✓, ✗, ✓)
    case appleDeleted              // (✗, ✓, ✓)
    case bothDeleted               // (✗, ✗, ✓)
    case ghost                     // (✗, ✗, ✗) — should never reach handlers
}

public extension IdentityCase {
    static func classify(
        appleExists: Bool,
        familyhubExists: Bool,
        mappingExists: Bool
    ) -> IdentityCase {
        switch (appleExists, familyhubExists, mappingExists) {
        case (true,  false, false): return .newOnApple
        case (false, true,  false): return .newOnFamilyhub
        case (true,  true,  false): return .bothNoMapping
        case (true,  true,  true):  return .normalSync
        case (true,  false, true):  return .familyhubDeleted
        case (false, true,  true):  return .appleDeleted
        case (false, false, true):  return .bothDeleted
        case (false, false, false): return .ghost
        }
    }
}

/// One item-level reconciliation step.
public protocol ItemHandler: Sendable {
    associatedtype FHItem
    func reconcile(
        apple: Reminder?,
        familyhub: FHItem?,
        mapping: TaskMappingRecord?
    ) async throws
}
```

- [ ] **Step 2: Verify compiles**

Run: `swift build`
Expected: Compiles.

- [ ] **Step 3: Commit**

```bash
git add Sources/RemsyncCore/Sync/ItemHandler.swift
git commit -m "feat(sync): ItemHandler protocol + 8-case IdentityCase classifier"
```

---

## Task 18: NonRecurringTaskItemHandler — happy-path cases

**Files:**
- Create: `Sources/RemsyncCore/Sync/NonRecurringTaskItemHandler.swift`
- Create: `Tests/RemsyncCoreTests/NonRecurringHandlerTests.swift`

- [ ] **Step 1: Write the test (creates and deletes)**

```swift
import Testing
import Foundation
@testable import RemsyncCore

@Test func newOnApple_createsOnFH_andRecordsMapping() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)
    let appleID = try await env.reminders.create(
        inCalendarID: "cal",
        draft: ReminderDraft(title: "Walk dog"))

    let handler = NonRecurringTaskItemHandler(
        reminders: env.reminders,
        familyhub: env.familyhub,
        state: env.state,
        listMapping: listMapping
    )
    let apple = try await env.reminders.reminder(id: appleID)
    try await handler.reconcile(apple: apple, familyhub: nil, mapping: nil)

    let allFH = try await env.familyhub.tasks.list(listID: 10, includeCompleted: false)
    #expect(allFH.contains { $0.title == "Walk dog" })
    let mapping = try await env.state.read { db in
        try TaskMappingRecord.fetchOne(db, key: appleID)
    }
    #expect(mapping != nil)
    #expect(mapping?.familyhubTaskID == allFH.first?.id)
}

@Test func newOnFH_createsOnApple_andRecordsMapping() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)
    let fhTask = try await env.familyhub.tasks.create(
        FHTaskDraft(listId: 10, title: "Buy milk", assigneeId: nil, notes: nil,
                    dueAt: nil, dueHasTime: false, rrule: nil,
                    recurFromCompletion: false, priority: 0, sortOrder: 0, tagIds: nil)
    )
    let handler = NonRecurringTaskItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: listMapping)
    try await handler.reconcile(apple: nil, familyhub: fhTask, mapping: nil)

    let appleAll = try await env.reminders.reminders(inCalendarID: "cal", includeCompleted: false)
    #expect(appleAll.contains { $0.draft.title == "Buy milk" })
}

@Test func fhDeleted_deletesAppleAndDropsMapping() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)
    let appleID = try await env.reminders.create(
        inCalendarID: "cal", draft: ReminderDraft(title: "x"))
    let mappingRow = TaskMappingRecord(
        appleReminderID: appleID, familyhubTaskID: 555, appleCalendarID: "cal",
        appleSnapshotHash: "h", familyhubSnapshotHash: "h",
        titleHash: nil, notesHash: nil, dueAtHash: nil, priorityHash: nil,
        completedHash: nil, tagsHash: nil,
        lastSyncedAt: Date(), previousAppleReminderID: nil)
    try await env.state.write { db in try mappingRow.insert(db) }

    let handler = NonRecurringTaskItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: listMapping)
    let apple = try await env.reminders.reminder(id: appleID)
    try await handler.reconcile(apple: apple, familyhub: nil, mapping: mappingRow)

    let appleStill = try await env.reminders.reminder(id: appleID)
    #expect(appleStill == nil)
    let mapStill = try await env.state.read { db in
        try TaskMappingRecord.fetchOne(db, key: appleID)
    }
    #expect(mapStill == nil)
}

@Test func appleDeleted_deletesFHAndDropsMapping() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)
    let fhTask = try await env.familyhub.tasks.create(
        FHTaskDraft(listId: 10, title: "X", assigneeId: nil, notes: nil,
                    dueAt: nil, dueHasTime: false, rrule: nil,
                    recurFromCompletion: false, priority: 0, sortOrder: 0, tagIds: nil))
    let row = TaskMappingRecord(
        appleReminderID: "stale-apple", familyhubTaskID: fhTask.id,
        appleCalendarID: "cal",
        appleSnapshotHash: "h", familyhubSnapshotHash: "h",
        titleHash: nil, notesHash: nil, dueAtHash: nil, priorityHash: nil,
        completedHash: nil, tagsHash: nil, lastSyncedAt: Date(), previousAppleReminderID: nil)
    try await env.state.write { db in try row.insert(db) }

    let handler = NonRecurringTaskItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: listMapping)
    try await handler.reconcile(apple: nil, familyhub: fhTask, mapping: row)

    let fhAll = try await env.familyhub.tasks.list(listID: 10, includeCompleted: true)
    #expect(fhAll.contains { $0.id == fhTask.id } == false)
    let mapStill = try await env.state.read { db in
        try TaskMappingRecord.fetchOne(db, key: "stale-apple")
    }
    #expect(mapStill == nil)
}

// MARK: - Test environment

actor TestEnv {
    let state: StateStore
    let reminders = MockRemindersClient()
    let familyhub = InMemoryFamilyHubClient()

    init() throws {
        self.state = try StateStore(path: .inMemory)
        self.reminders.installedCalendars = [MockCalendar(id: "cal", title: "C")]
    }

    func installListMapping(appleCalID: String, fhListID: Int) async throws -> ListMappingRecord {
        let row = ListMappingRecord(
            appleCalendarID: appleCalID,
            appleCalendarTitle: "C",
            kind: .task,
            familyhubListID: fhListID,
            familyhubStoreID: nil,
            enabled: true,
            lastSyncedAt: nil)
        try await state.write { db in try row.insert(db) }
        return row
    }
}

// In-memory FamilyHubClient for handler/strategy tests
final class InMemoryFamilyHubClient: FamilyHubClient, @unchecked Sendable {
    let tasks: FHTaskAPI
    let lists: FHListAPI
    init() {
        let store = TaskStorage()
        tasks = InMemoryTaskAPI(storage: store)
        lists = InMemoryListAPI()
    }
}

actor TaskStorage {
    var tasks: [Int: FHTask] = [:]
    var nextID: Int = 1
}

final class InMemoryTaskAPI: FHTaskAPI, @unchecked Sendable {
    let storage: TaskStorage
    init(storage: TaskStorage) { self.storage = storage }

    func list(listID: Int?, includeCompleted: Bool) async throws -> [FHTask] {
        await storage.tasks.values.filter { t in
            (listID == nil || t.listId == listID!) &&
            (includeCompleted || t.completedAt == nil)
        }.sorted { $0.id < $1.id }
    }

    func create(_ draft: FHTaskDraft) async throws -> FHTask {
        await withCheckedContinuation { (cont: CheckedContinuation<FHTask, Never>) in
            Task {
                let id = await storage.nextID
                await storage.setNextID(id + 1)
                let now = Date()
                let task = FHTask(
                    id: id, listId: draft.listId, assigneeId: draft.assigneeId,
                    title: draft.title, notes: draft.notes,
                    dueAt: draft.dueAt, dueHasTime: draft.dueHasTime,
                    rrule: draft.rrule, recurFromCompletion: draft.recurFromCompletion,
                    priority: draft.priority, completedAt: nil, completedBy: nil,
                    sortOrder: draft.sortOrder, createdAt: now, updatedAt: now)
                await storage.put(id: id, task: task)
                cont.resume(returning: task)
            }
        }
    }

    func update(id: Int, patch: FHTaskPatch) async throws -> FHTask {
        await withCheckedContinuation { (cont: CheckedContinuation<FHTask, Never>) in
            Task {
                var task = await storage.tasks[id]!
                if let v = patch.title { task = task.replacing(title: v) }
                if let v = patch.priority { task = task.replacing(priority: v) }
                if case let .value(v) = patch.notes  { task = task.replacing(notes: v) }
                if case .null         = patch.notes  { task = task.replacing(notes: nil) }
                if case let .value(v) = patch.dueAt  { task = task.replacing(dueAt: v) }
                if case .null         = patch.dueAt  { task = task.replacing(dueAt: nil) }
                if let v = patch.dueHasTime { task = task.replacing(dueHasTime: v) }
                if let v = patch.listId { task = task.replacing(listId: v) }
                await storage.put(id: id, task: task)
                cont.resume(returning: task)
            }
        }
    }

    func delete(id: Int) async throws { await storage.remove(id: id) }

    func complete(id: Int, action: FHCompleteAction, completedBy: Int?) async throws -> FHTask {
        var task = await storage.tasks[id]!
        let now = Date()
        task = task.replacing(completedAt: action == .complete ? now : nil)
        await storage.put(id: id, task: task)
        return task
    }

    func skip(id: Int) async throws -> FHSkipResult {
        return .seriesDeleted
    }
}

extension TaskStorage {
    func setNextID(_ id: Int) { nextID = id }
    func put(id: Int, task: FHTask) { tasks[id] = task }
    func remove(id: Int) { tasks.removeValue(forKey: id) }
}

extension FHTask {
    func replacing(title: String? = nil, notes: String?? = nil, dueAt: Date?? = nil,
                   dueHasTime: Bool? = nil, priority: Int? = nil,
                   completedAt: Date?? = nil, listId: Int? = nil) -> FHTask {
        FHTask(
            id: id,
            listId: listId ?? self.listId,
            assigneeId: assigneeId,
            title: title ?? self.title,
            notes: notes == nil ? self.notes : notes!,
            dueAt: dueAt == nil ? self.dueAt : dueAt!,
            dueHasTime: dueHasTime ?? self.dueHasTime,
            rrule: rrule, recurFromCompletion: recurFromCompletion,
            priority: priority ?? self.priority,
            completedAt: completedAt == nil ? self.completedAt : completedAt!,
            completedBy: completedBy,
            sortOrder: sortOrder, createdAt: createdAt, updatedAt: Date())
    }
}

final class InMemoryListAPI: FHListAPI, @unchecked Sendable {
    func list() async throws -> [FHList] {
        [FHList(id: 10, name: "Chores", color: "blue", ownerId: nil,
                kind: .chores, system: .none, displayOrder: 1)]
    }
}
```

- [ ] **Step 2: Run tests — expect failure**

Run: `swift test`
Expected: `NonRecurringTaskItemHandler` not found.

- [ ] **Step 3: Implement `NonRecurringTaskItemHandler.swift`**

```swift
import Foundation
import GRDB

public struct NonRecurringTaskItemHandler: ItemHandler {
    public typealias FHItem = FHTask

    let reminders: RemindersClient
    let familyhub: FamilyHubClient
    let state: StateStore
    let listMapping: ListMappingRecord

    public init(
        reminders: RemindersClient,
        familyhub: FamilyHubClient,
        state: StateStore,
        listMapping: ListMappingRecord
    ) {
        self.reminders = reminders
        self.familyhub = familyhub
        self.state = state
        self.listMapping = listMapping
    }

    public func reconcile(
        apple: Reminder?,
        familyhub fhTask: FHTask?,
        mapping: TaskMappingRecord?
    ) async throws {
        let identity = IdentityCase.classify(
            appleExists: apple != nil,
            familyhubExists: fhTask != nil,
            mappingExists: mapping != nil
        )

        switch identity {
        case .newOnApple:
            try await handleNewOnApple(apple!)
        case .newOnFamilyhub:
            try await handleNewOnFamilyhub(fhTask!)
        case .bothNoMapping:
            Log.sync.warning("conflict: both sides have an item but no mapping; surfacing to user")
            // For now, log and skip. Reconciliation wizard (Phase 5) will resolve.
        case .normalSync:
            try await handleNormalSync(apple: apple!, fhTask: fhTask!, mapping: mapping!)
        case .familyhubDeleted:
            try await handleFamilyhubDeleted(apple: apple!, mapping: mapping!)
        case .appleDeleted:
            try await handleAppleDeleted(fhTask: fhTask!, mapping: mapping!)
        case .bothDeleted:
            try await dropMapping(mapping!.appleReminderID)
        case .ghost:
            Log.sync.error("ghost classification: should not occur")
        }
    }

    // MARK: - Cases

    private func handleNewOnApple(_ apple: Reminder) async throws {
        guard let fhListID = listMapping.familyhubListID else {
            throw RemsyncError.persistenceFailure(reason: "task-mapping with no fh list id")
        }
        let draft = FieldMapper.fhDraftFor(reminder: apple.draft, inFHListID: fhListID)
        let created = try await familyhub.tasks.create(draft)
        try await recordMapping(apple: apple, fhTask: created)
    }

    private func handleNewOnFamilyhub(_ fhTask: FHTask) async throws {
        let draft = FieldMapper.draftFor(fhTask: fhTask)
        let appleID = try await reminders.create(
            inCalendarID: listMapping.appleCalendarID,
            draft: draft
        )
        guard let apple = try await reminders.reminder(id: appleID) else {
            throw RemsyncError.eventKitFailure(reason: "just-created reminder \(appleID) not retrievable")
        }
        try await recordMapping(apple: apple, fhTask: fhTask)
    }

    private func handleNormalSync(apple: Reminder, fhTask: FHTask, mapping: TaskMappingRecord) async throws {
        let appleNow = FieldMapper.appleSnapshotHashes(for: apple.draft)
        let fhNow    = FieldMapper.fhSnapshotHashes(for: fhTask)

        // Title
        let title = ConflictResolver.resolve(
            appleValue: apple.draft.title, appleChanged: appleNow.title != (mapping.titleHash ?? ""),
            familyhubValue: fhTask.title, familyhubChanged: fhNow.title != (mapping.titleHash ?? "")
        )
        // Notes
        let notes = ConflictResolver.resolve(
            appleValue: apple.draft.notes, appleChanged: appleNow.notes != (mapping.notesHash ?? ""),
            familyhubValue: fhTask.notes, familyhubChanged: fhNow.notes != (mapping.notesHash ?? "")
        )
        // dueAt + dueHasTime treated as one unit
        let dueChangedApple = appleNow.dueAt != (mapping.dueAtHash ?? "")
        let dueChangedFH    = fhNow.dueAt    != (mapping.dueAtHash ?? "")
        let due = ConflictResolver.resolve(
            appleValue: (apple.draft.dueDate, apple.draft.dueIncludesTime),
            appleChanged: dueChangedApple,
            familyhubValue: (fhTask.dueAt, fhTask.dueHasTime),
            familyhubChanged: dueChangedFH
        )
        // Priority
        let priority = ConflictResolver.resolve(
            appleValue: PriorityMapper.fromApple(apple.draft.priority),
            appleChanged: appleNow.priority != (mapping.priorityHash ?? ""),
            familyhubValue: fhTask.priority,
            familyhubChanged: fhNow.priority != (mapping.priorityHash ?? "")
        )
        // Completion
        let completion = ConflictResolver.resolve(
            appleValue: apple.draft.isCompleted,
            appleChanged: appleNow.completed != (mapping.completedHash ?? ""),
            familyhubValue: fhTask.completedAt != nil,
            familyhubChanged: fhNow.completed != (mapping.completedHash ?? "")
        )

        try await applyResolutions(
            apple: apple, fhTask: fhTask, mapping: mapping,
            title: title, notes: notes, due: due, priority: priority, completion: completion,
            appleNow: appleNow, fhNow: fhNow
        )
    }

    private func applyResolutions(
        apple: Reminder, fhTask: FHTask, mapping: TaskMappingRecord,
        title: ConflictResolution<String>,
        notes: ConflictResolution<String?>,
        due: ConflictResolution<(Date?, Bool)>,
        priority: ConflictResolution<Int>,
        completion: ConflictResolution<Bool>,
        appleNow: FieldMapper.SnapshotFields,
        fhNow: FieldMapper.SnapshotFields
    ) async throws {
        // Build updated Apple draft and FH patch incrementally.
        var newAppleDraft = apple.draft
        var patch = FHTaskPatch()

        func setAppleTitle(_ v: String) { newAppleDraft.title = v }
        func setAppleNotes(_ v: String?) { newAppleDraft.notes = v }
        func setAppleDue(_ v: (Date?, Bool)) {
            newAppleDraft.dueDate = v.0
            newAppleDraft.dueIncludesTime = v.1
        }
        func setApplePriority(_ fh: Int) { newAppleDraft.priority = PriorityMapper.toApple(fh) }
        func setAppleCompletion(_ v: Bool) {
            newAppleDraft.isCompleted = v
            newAppleDraft.completionDate = v ? Date() : nil
        }

        switch title {
        case .noChange: break
        case .applyToApple(let v): setAppleTitle(v)
        case .applyToFamilyhub(let v): patch.title = v
        }
        switch notes {
        case .noChange: break
        case .applyToApple(let v): setAppleNotes(v)
        case .applyToFamilyhub(let v): patch.notes = v.map { .value($0) } ?? .null
        }
        switch due {
        case .noChange: break
        case .applyToApple(let v): setAppleDue(v)
        case .applyToFamilyhub(let v):
            patch.dueAt = v.0.map { .value($0) } ?? .null
            patch.dueHasTime = v.1
        }
        switch priority {
        case .noChange: break
        case .applyToApple(let v): setApplePriority(v)
        case .applyToFamilyhub(let v): patch.priority = v
        }
        // Completion handled separately via /complete endpoint
        var fhCompletionAction: FHCompleteAction?
        switch completion {
        case .noChange: break
        case .applyToApple(let v): setAppleCompletion(v)
        case .applyToFamilyhub(let v):
            fhCompletionAction = v ? .complete : .uncomplete
        }

        // Apply Apple-side updates
        if newAppleDraft != apple.draft {
            try await reminders.update(id: apple.id, with: newAppleDraft)
        }

        // Apply FH-side updates
        var updatedFH = fhTask
        if patch != FHTaskPatch() {
            patch.listId = fhTask.listId  // defense vs auto-routing
            updatedFH = try await familyhub.tasks.update(id: fhTask.id, patch: patch)
        }
        if let action = fhCompletionAction {
            updatedFH = try await familyhub.tasks.complete(
                id: updatedFH.id, action: action, completedBy: nil)
        }

        // Re-hash and persist new mapping
        let finalApple = try await reminders.reminder(id: apple.id)
        let newAppleHashes = FieldMapper.appleSnapshotHashes(for: finalApple?.draft ?? newAppleDraft)
        let newFHHashes = FieldMapper.fhSnapshotHashes(for: updatedFH)
        var updated = mapping
        updated.appleSnapshotHash = newAppleHashes.combined
        updated.familyhubSnapshotHash = newFHHashes.combined
        updated.titleHash = newAppleHashes.title
        updated.notesHash = newAppleHashes.notes
        updated.dueAtHash = newAppleHashes.dueAt
        updated.priorityHash = newAppleHashes.priority
        updated.completedHash = newAppleHashes.completed
        updated.lastSyncedAt = Date()
        try await state.write { db in try updated.update(db) }
    }

    private func handleFamilyhubDeleted(apple: Reminder, mapping: TaskMappingRecord) async throws {
        try await reminders.delete(id: apple.id)
        try await dropMapping(mapping.appleReminderID)
    }

    private func handleAppleDeleted(fhTask: FHTask, mapping: TaskMappingRecord) async throws {
        try await familyhub.tasks.delete(id: fhTask.id)
        try await dropMapping(mapping.appleReminderID)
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

- [ ] **Step 4: Run tests — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Sync/NonRecurringTaskItemHandler.swift Tests/RemsyncCoreTests/NonRecurringHandlerTests.swift
git commit -m "feat(sync): NonRecurringTaskItemHandler — all 8 identity cases"
```

---

## Task 19: NonRecurringTaskItemHandler — normalSync conflict cases

**Files:**
- Modify: `Tests/RemsyncCoreTests/NonRecurringHandlerTests.swift`

The handler already implements `normalSync`; add tests proving conflict semantics work.

- [ ] **Step 1: Append tests**

```swift
@Test func normalSync_appleEditOnly_pushesToFH() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)
    let fhTask = try await env.familyhub.tasks.create(
        FHTaskDraft(listId: 10, title: "Original", assigneeId: nil, notes: nil,
                    dueAt: nil, dueHasTime: false, rrule: nil,
                    recurFromCompletion: false, priority: 0, sortOrder: 0, tagIds: nil))
    let appleID = try await env.reminders.create(
        inCalendarID: "cal", draft: ReminderDraft(title: "Original"))

    // Record mapping with snapshot hashes matching "Original"
    let initApple = ReminderDraft(title: "Original")
    let initAppleH = FieldMapper.appleSnapshotHashes(for: initApple)
    let initFHH = FieldMapper.fhSnapshotHashes(for: fhTask)
    let row = TaskMappingRecord(
        appleReminderID: appleID, familyhubTaskID: fhTask.id, appleCalendarID: "cal",
        appleSnapshotHash: initAppleH.combined,
        familyhubSnapshotHash: initFHH.combined,
        titleHash: initAppleH.title, notesHash: initAppleH.notes,
        dueAtHash: initAppleH.dueAt, priorityHash: initAppleH.priority,
        completedHash: initAppleH.completed, tagsHash: nil,
        lastSyncedAt: Date(), previousAppleReminderID: nil)
    try await env.state.write { db in try row.insert(db) }

    // Now edit Apple side
    try await env.reminders.update(id: appleID, with: ReminderDraft(title: "Apple Edited"))
    let apple = try await env.reminders.reminder(id: appleID)

    let handler = NonRecurringTaskItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: listMapping)
    try await handler.reconcile(apple: apple, familyhub: fhTask, mapping: row)

    let fhResult = try await env.familyhub.tasks.list(listID: 10, includeCompleted: false)
    #expect(fhResult.first?.title == "Apple Edited")
}

@Test func normalSync_bothEdited_familyhubWins() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)
    let fhTask = try await env.familyhub.tasks.create(
        FHTaskDraft(listId: 10, title: "Original", assigneeId: nil, notes: nil,
                    dueAt: nil, dueHasTime: false, rrule: nil,
                    recurFromCompletion: false, priority: 0, sortOrder: 0, tagIds: nil))
    let appleID = try await env.reminders.create(
        inCalendarID: "cal", draft: ReminderDraft(title: "Original"))

    let initApple = ReminderDraft(title: "Original")
    let initAppleH = FieldMapper.appleSnapshotHashes(for: initApple)
    let initFHH = FieldMapper.fhSnapshotHashes(for: fhTask)
    let row = TaskMappingRecord(
        appleReminderID: appleID, familyhubTaskID: fhTask.id, appleCalendarID: "cal",
        appleSnapshotHash: initAppleH.combined,
        familyhubSnapshotHash: initFHH.combined,
        titleHash: initAppleH.title, notesHash: initAppleH.notes,
        dueAtHash: initAppleH.dueAt, priorityHash: initAppleH.priority,
        completedHash: initAppleH.completed, tagsHash: nil,
        lastSyncedAt: Date(), previousAppleReminderID: nil)
    try await env.state.write { db in try row.insert(db) }

    // Both sides edited the title
    try await env.reminders.update(id: appleID, with: ReminderDraft(title: "Apple Says"))
    var fhPatch = FHTaskPatch()
    fhPatch.title = "FH Says"
    fhPatch.listId = 10
    let fhEdited = try await env.familyhub.tasks.update(id: fhTask.id, patch: fhPatch)

    let apple = try await env.reminders.reminder(id: appleID)
    let handler = NonRecurringTaskItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: listMapping)
    try await handler.reconcile(apple: apple, familyhub: fhEdited, mapping: row)

    // Apple should now match FH ("FH Says")
    let appleFinal = try await env.reminders.reminder(id: appleID)
    #expect(appleFinal?.draft.title == "FH Says")
    let fhFinal = try await env.familyhub.tasks.list(listID: 10, includeCompleted: false)
    #expect(fhFinal.first?.title == "FH Says")
}

@Test func normalSync_completionOnAppleOnly_completesFH() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)
    let fhTask = try await env.familyhub.tasks.create(
        FHTaskDraft(listId: 10, title: "T", assigneeId: nil, notes: nil,
                    dueAt: nil, dueHasTime: false, rrule: nil,
                    recurFromCompletion: false, priority: 0, sortOrder: 0, tagIds: nil))
    let appleID = try await env.reminders.create(
        inCalendarID: "cal", draft: ReminderDraft(title: "T"))

    let initApple = ReminderDraft(title: "T")
    let initAppleH = FieldMapper.appleSnapshotHashes(for: initApple)
    let initFHH = FieldMapper.fhSnapshotHashes(for: fhTask)
    let row = TaskMappingRecord(
        appleReminderID: appleID, familyhubTaskID: fhTask.id, appleCalendarID: "cal",
        appleSnapshotHash: initAppleH.combined,
        familyhubSnapshotHash: initFHH.combined,
        titleHash: initAppleH.title, notesHash: initAppleH.notes,
        dueAtHash: initAppleH.dueAt, priorityHash: initAppleH.priority,
        completedHash: initAppleH.completed, tagsHash: nil,
        lastSyncedAt: Date(), previousAppleReminderID: nil)
    try await env.state.write { db in try row.insert(db) }

    try await env.reminders.setCompleted(id: appleID, completed: true, date: Date())
    let apple = try await env.reminders.reminder(id: appleID)

    let handler = NonRecurringTaskItemHandler(
        reminders: env.reminders, familyhub: env.familyhub,
        state: env.state, listMapping: listMapping)
    try await handler.reconcile(apple: apple, familyhub: fhTask, mapping: row)

    let fhFinal = try await env.familyhub.tasks.list(listID: 10, includeCompleted: true)
    #expect(fhFinal.first?.completedAt != nil)
}
```

- [ ] **Step 2: Run tests — expect pass (no implementation change required)**

Run: `swift test`
Expected: New tests pass.

- [ ] **Step 3: Commit**

```bash
git add Tests/RemsyncCoreTests/NonRecurringHandlerTests.swift
git commit -m "test(sync): conflict resolution scenarios for NonRecurringTaskItemHandler"
```

---

## Task 20: ListSyncStrategy protocol + TaskListSyncStrategy

**Files:**
- Create: `Sources/RemsyncCore/Sync/ListSyncStrategy.swift`
- Create: `Sources/RemsyncCore/Sync/TaskListSyncStrategy.swift`
- Create: `Tests/RemsyncCoreTests/TaskListStrategyTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
import Foundation
@testable import RemsyncCore

@Test func strategyEnumeratesBothSidesAndDispatches() async throws {
    let env = TestEnv()
    let listMapping = try await env.installListMapping(appleCalID: "cal", fhListID: 10)
    // Apple-only item
    _ = try await env.reminders.create(inCalendarID: "cal", draft: ReminderDraft(title: "Apple-only"))
    // FH-only item
    _ = try await env.familyhub.tasks.create(
        FHTaskDraft(listId: 10, title: "FH-only", assigneeId: nil, notes: nil,
                    dueAt: nil, dueHasTime: false, rrule: nil,
                    recurFromCompletion: false, priority: 0, sortOrder: 0, tagIds: nil))

    let strategy = TaskListSyncStrategy(
        mapping: listMapping,
        reminders: env.reminders,
        familyhub: env.familyhub,
        state: env.state
    )
    try await strategy.runSync()

    let appleAll = try await env.reminders.reminders(inCalendarID: "cal", includeCompleted: true)
    let fhAll = try await env.familyhub.tasks.list(listID: 10, includeCompleted: true)
    #expect(appleAll.contains { $0.draft.title == "FH-only" })
    #expect(fhAll.contains { $0.title == "Apple-only" })
}
```

- [ ] **Step 2: Run tests — expect failure**

Run: `swift test`
Expected: `TaskListSyncStrategy` not found.

- [ ] **Step 3: Implement `ListSyncStrategy.swift`**

```swift
import Foundation

public protocol ListSyncStrategy: Sendable {
    var mapping: ListMappingRecord { get }
    func runSync() async throws
}
```

- [ ] **Step 4: Implement `TaskListSyncStrategy.swift`**

```swift
import Foundation
import GRDB

public struct TaskListSyncStrategy: ListSyncStrategy {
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
        let mappingsByApple = Dictionary(uniqueKeysWithValues: mappings.map { ($0.appleReminderID, $0) })
        let mappingsByFH = Dictionary(uniqueKeysWithValues: mappings.map { ($0.familyhubTaskID, $0) })

        let handler = NonRecurringTaskItemHandler(
            reminders: reminders, familyhub: familyhub,
            state: state, listMapping: mapping)

        // 1. Items with a mapping: pair them up.
        var visitedApple = Set<String>()
        var visitedFH = Set<Int>()
        for m in mappings {
            let apple = applesByID[m.appleReminderID]
            let fh = fhByID[m.familyhubTaskID]
            try await handler.reconcile(apple: apple, familyhub: fh, mapping: m)
            visitedApple.insert(m.appleReminderID)
            visitedFH.insert(m.familyhubTaskID)
        }
        // 2. Apple items without mapping → newOnApple
        for apple in appleItems where !visitedApple.contains(apple.id) {
            // Recurring filter for Phase 1: skip if FH counterpart wouldn't be non-recurring.
            // (Phase 1 only handles non-recurring; recurring on Apple is deferred to Phase 2.)
            try await handler.reconcile(apple: apple, familyhub: nil, mapping: nil)
        }
        // 3. FH items without mapping → newOnFamilyhub
        //    Phase 1: skip FH tasks where rrule != nil; recurring sync is Phase 2.
        for fh in fhItems where !visitedFH.contains(fh.id) {
            if fh.rrule != nil {
                Log.sync.info("skipping recurring FH task \(fh.id) — recurrence handled in Phase 2")
                continue
            }
            try await handler.reconcile(apple: nil, familyhub: fh, mapping: nil)
        }

        // 4. Update list-mapping timestamp
        var updated = mapping
        updated.lastSyncedAt = Date()
        try await state.write { db in try updated.update(db) }
    }
}
```

- [ ] **Step 5: Run tests — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 6: Commit**

```bash
git add Sources/RemsyncCore/Sync/ListSyncStrategy.swift Sources/RemsyncCore/Sync/TaskListSyncStrategy.swift Tests/RemsyncCoreTests/TaskListStrategyTests.swift
git commit -m "feat(sync): ListSyncStrategy protocol + TaskListSyncStrategy"
```

---

## Task 21: SyncCoordinator

**Files:**
- Create: `Sources/RemsyncCore/Sync/SyncCoordinator.swift`
- Create: `Tests/RemsyncCoreTests/SyncCoordinatorTests.swift`

- [ ] **Step 1: Write the test**

```swift
import Testing
import Foundation
@testable import RemsyncCore

@Test func coordinatorRunsEnabledMappingsAndSkipsDisabled() async throws {
    let state = try StateStore(path: .inMemory)
    let reminders = MockRemindersClient()
    reminders.calendars = [MockCalendar(id: "a", title: "A"), MockCalendar(id: "b", title: "B")]
    let fh = InMemoryFamilyHubClient()

    let enabled = ListMappingRecord(
        appleCalendarID: "a", appleCalendarTitle: "A", kind: .task,
        familyhubListID: 1, familyhubStoreID: nil,
        enabled: true, lastSyncedAt: nil)
    let disabled = ListMappingRecord(
        appleCalendarID: "b", appleCalendarTitle: "B", kind: .task,
        familyhubListID: 2, familyhubStoreID: nil,
        enabled: false, lastSyncedAt: nil)
    try await state.write { db in try enabled.insert(db); try disabled.insert(db) }

    _ = try await reminders.create(inCalendarID: "a", draft: ReminderDraft(title: "A item"))
    _ = try await reminders.create(inCalendarID: "b", draft: ReminderDraft(title: "B item"))

    let coordinator = SyncCoordinator(state: state, reminders: reminders, familyhub: fh)
    try await coordinator.runOnce()

    let aFH = try await fh.tasks.list(listID: 1, includeCompleted: true)
    let bFH = try await fh.tasks.list(listID: 2, includeCompleted: true)
    #expect(aFH.contains { $0.title == "A item" })
    #expect(bFH.contains { $0.title == "B item" } == false)
}

@Test func coordinatorSkipsGroceryMappingsInPhase1() async throws {
    let state = try StateStore(path: .inMemory)
    let reminders = MockRemindersClient()
    reminders.calendars = [MockCalendar(id: "g", title: "Groceries")]
    let fh = InMemoryFamilyHubClient()

    let grocery = ListMappingRecord(
        appleCalendarID: "g", appleCalendarTitle: "G", kind: .grocery,
        familyhubListID: nil, familyhubStoreID: 5,
        enabled: true, lastSyncedAt: nil)
    try await state.write { db in try grocery.insert(db) }
    _ = try await reminders.create(inCalendarID: "g", draft: ReminderDraft(title: "Milk"))

    let coordinator = SyncCoordinator(state: state, reminders: reminders, familyhub: fh)
    try await coordinator.runOnce()
    // Phase 1: grocery mappings are skipped, so no FH writes happen.
    let allFH = try await fh.tasks.list(listID: nil, includeCompleted: true)
    #expect(allFH.isEmpty)
}
```

- [ ] **Step 2: Run tests — expect failure**

Run: `swift test`
Expected: `SyncCoordinator` not found.

- [ ] **Step 3: Implement `SyncCoordinator.swift`**

```swift
import Foundation
import GRDB

public actor SyncCoordinator {
    let state: StateStore
    let reminders: RemindersClient
    let familyhub: FamilyHubClient

    public init(
        state: StateStore,
        reminders: RemindersClient,
        familyhub: FamilyHubClient
    ) {
        self.state = state
        self.reminders = reminders
        self.familyhub = familyhub
    }

    /// Run a single full pass over all enabled mappings.
    public func runOnce() async throws {
        Log.sync.info("sync pass starting")
        let mappings = try await state.read { db in
            try ListMappingRecord
                .filter(Column("enabled") == true)
                .fetchAll(db)
        }
        for mapping in mappings {
            do {
                try await runMapping(mapping)
            } catch {
                Log.sync.error("mapping \(mapping.appleCalendarID) failed: \(error.localizedDescription)")
            }
        }
        Log.sync.info("sync pass complete")
    }

    private func runMapping(_ mapping: ListMappingRecord) async throws {
        switch mapping.kind {
        case .task:
            let strategy = TaskListSyncStrategy(
                mapping: mapping,
                reminders: reminders,
                familyhub: familyhub,
                state: state)
            try await strategy.runSync()
        case .grocery:
            // Deferred to Phase 3.
            Log.sync.info("grocery mapping \(mapping.appleCalendarID) skipped — Phase 3")
        }
    }
}
```

- [ ] **Step 4: Run tests — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 5: Commit**

```bash
git add Sources/RemsyncCore/Sync/SyncCoordinator.swift Tests/RemsyncCoreTests/SyncCoordinatorTests.swift
git commit -m "feat(sync): SyncCoordinator — single-pass over enabled mappings"
```

---

## Task 22: CLI — config bootstrap and `sync` command

**Files:**
- Modify: `Sources/remsync-cli/main.swift`

- [ ] **Step 1: Replace `main.swift` with a real entry point**

```swift
import Foundation
import RemsyncCore

@main
struct RemsyncCLI {
    static func main() async {
        let args = Array(CommandLine.arguments.dropFirst())
        guard let cmd = args.first else {
            printUsage()
            return
        }
        do {
            switch cmd {
            case "sync":   try await runSync()
            case "init":   try await runInit()
            case "status": try await runStatus()
            case "ping":   try await runPing()
            case "help", "-h", "--help": printUsage()
            default:
                FileHandle.standardError.write(Data("unknown command: \(cmd)\n".utf8))
                printUsage()
                exit(2)
            }
        } catch let err as RemsyncError {
            FileHandle.standardError.write(Data("error: \(err.errorDescription ?? "unknown")\n".utf8))
            exit(1)
        } catch {
            FileHandle.standardError.write(Data("error: \(error.localizedDescription)\n".utf8))
            exit(1)
        }
    }

    static func printUsage() {
        print("""
        remsync <command>

          init     Create a default config.yaml and prompt for FH token
          ping     Test FamilyHub connectivity (GET /api/lists)
          sync     Run one sync pass over all enabled mappings
          status   Print current mappings and last sync timestamps
          help     Show this help

        Config: ~/Library/Application Support/remsync/config.yaml
        Token:  stored in Keychain under service=remsync
        """)
    }

    // MARK: - Commands

    static func loadConfig() throws -> Config {
        try ConfigStore.load(from: ConfigStore.defaultURL())
    }

    static func runInit() async throws {
        let url = ConfigStore.defaultURL()
        if !FileManager.default.fileExists(atPath: url.path) {
            try ConfigStore.save(Config.defaultValues, to: url)
            print("Wrote default config to \(url.path)")
            print("Edit base_url, then run: remsync init  again to enter a token.")
            return
        }
        let cfg = try ConfigStore.load(from: url)
        print("Enter FamilyHub bearer token (fh_…):")
        guard let token = readLine(), !token.isEmpty else {
            print("Aborted.")
            return
        }
        let keychain = KeychainTokenStore()
        try keychain.setToken(token, for: cfg.familyhub.bearerTokenKeychainID)
        print("Token saved to Keychain under service=remsync key=\(cfg.familyhub.bearerTokenKeychainID)")
    }

    static func runPing() async throws {
        let cfg = try loadConfig()
        let keychain = KeychainTokenStore()
        guard let token = try keychain.token(for: cfg.familyhub.bearerTokenKeychainID) else {
            throw RemsyncError.configInvalid(reason: "no FH token in keychain; run `remsync init`")
        }
        let client = FamilyHubHTTPClient(
            baseURL: cfg.familyhub.baseURL,
            tokenProvider: { token })
        let lists = try await client.lists.list()
        print("OK. FamilyHub returned \(lists.count) lists:")
        for l in lists { print("  [\(l.id)] \(l.name) (\(l.kind.rawValue))") }
    }

    static func runSync() async throws {
        let cfg = try loadConfig()
        let keychain = KeychainTokenStore()
        guard let token = try keychain.token(for: cfg.familyhub.bearerTokenKeychainID) else {
            throw RemsyncError.configInvalid(reason: "no FH token in keychain; run `remsync init`")
        }
        let dbURL = ConfigStore.defaultURL()
            .deletingLastPathComponent()
            .appendingPathComponent("state.sqlite")
        let state = try StateStore(path: .file(dbURL))
        let reminders = EventKitRemindersClient()
        let auth = try await reminders.requestAccess()
        guard auth == .authorized else {
            throw RemsyncError.eventKitDenied
        }
        let familyhub = FamilyHubHTTPClient(
            baseURL: cfg.familyhub.baseURL,
            tokenProvider: { token })
        let coordinator = SyncCoordinator(
            state: state, reminders: reminders, familyhub: familyhub)
        try await coordinator.runOnce()
        print("Sync complete.")
    }

    static func runStatus() async throws {
        let dbURL = ConfigStore.defaultURL()
            .deletingLastPathComponent()
            .appendingPathComponent("state.sqlite")
        let state = try StateStore(path: .file(dbURL))
        let mappings = try await state.read { db in
            try ListMappingRecord.fetchAll(db)
        }
        if mappings.isEmpty {
            print("No mappings configured. Use the (forthcoming) UI or insert rows manually.")
            return
        }
        print("Mappings:")
        for m in mappings {
            let target = m.kind == .task
                ? "list \(m.familyhubListID!)"
                : "store \(m.familyhubStoreID.map(String.init) ?? "Any Store")"
            let last = m.lastSyncedAt.map { "last \(ISO8601DateFormatter().string(from: $0))" } ?? "never"
            print("  \(m.appleCalendarTitle) (\(m.appleCalendarID)) → \(m.kind.rawValue) \(target) — \(last)")
        }
    }
}
```

- [ ] **Step 2: Build the executable**

Run: `swift build`
Expected: Compiles, no errors.

- [ ] **Step 3: Smoke test help**

Run: `.build/debug/remsync help`
Expected: Prints usage text.

- [ ] **Step 4: Smoke test init (creates the config file)**

Run: `.build/debug/remsync init`
Expected: Creates `~/Library/Application Support/remsync/config.yaml` with default values.

- [ ] **Step 5: Commit**

```bash
git add Sources/remsync-cli/main.swift
git commit -m "feat(cli): init, ping, sync, status commands"
```

---

## Task 23: List-mapping management CLI

**Files:**
- Modify: `Sources/remsync-cli/main.swift`

The UI from Phase 6 will own mappings eventually, but for Phase 1 we need a CLI command to manage them so we can actually test sync end-to-end.

- [ ] **Step 1: Add `map-list` and `unmap-list` commands**

In `main.swift`, extend the `switch cmd` block:

```swift
case "lists":       try await runLists()
case "map-list":    try await runMapList(args: Array(args.dropFirst()))
case "unmap-list":  try await runUnmapList(args: Array(args.dropFirst()))
```

Update `printUsage()` to include:

```
  lists                  List Apple Reminders lists and FH lists side by side
  map-list <apple-cal-id> task <fh-list-id>
                         Add a task list mapping
  unmap-list <apple-cal-id>
                         Remove a mapping
```

Add the implementations:

```swift
static func runLists() async throws {
    let cfg = try loadConfig()
    let keychain = KeychainTokenStore()
    guard let token = try keychain.token(for: cfg.familyhub.bearerTokenKeychainID) else {
        throw RemsyncError.configInvalid(reason: "no FH token in keychain; run `remsync init`")
    }
    let reminders = EventKitRemindersClient()
    let auth = try await reminders.requestAccess()
    guard auth == .authorized else { throw RemsyncError.eventKitDenied }
    let familyhub = FamilyHubHTTPClient(baseURL: cfg.familyhub.baseURL, tokenProvider: { token })

    async let appleAsync = reminders.calendars()
    async let fhAsync = familyhub.lists.list()
    let apple = try await appleAsync
    let fh = try await fhAsync

    print("Apple Reminders lists:")
    for c in apple { print("  \(c.id)  \(c.title)") }
    print("")
    print("FamilyHub lists:")
    for l in fh { print("  \(l.id)  \(l.name) (\(l.kind.rawValue))") }
}

static func runMapList(args: [String]) async throws {
    guard args.count >= 3, args[1] == "task", let fhID = Int(args[2]) else {
        throw RemsyncError.configInvalid(reason: "usage: map-list <apple-cal-id> task <fh-list-id>")
    }
    let appleCalID = args[0]
    let cfg = try loadConfig()
    let keychain = KeychainTokenStore()
    guard let token = try keychain.token(for: cfg.familyhub.bearerTokenKeychainID) else {
        throw RemsyncError.configInvalid(reason: "no FH token in keychain")
    }
    let reminders = EventKitRemindersClient()
    let auth = try await reminders.requestAccess()
    guard auth == .authorized else { throw RemsyncError.eventKitDenied }

    let cals = try await reminders.calendars()
    guard let cal = cals.first(where: { $0.id == appleCalID }) else {
        throw RemsyncError.configInvalid(reason: "no Apple calendar with id \(appleCalID)")
    }

    let _ = token   // ensure auth available (verifies FH config without using it)
    let dbURL = ConfigStore.defaultURL()
        .deletingLastPathComponent()
        .appendingPathComponent("state.sqlite")
    let state = try StateStore(path: .file(dbURL))
    let row = ListMappingRecord(
        appleCalendarID: cal.id, appleCalendarTitle: cal.title,
        kind: .task, familyhubListID: fhID, familyhubStoreID: nil,
        enabled: true, lastSyncedAt: nil)
    try await state.write { db in try row.insert(db) }
    print("Mapped Apple '\(cal.title)' → FH list \(fhID) (task kind)")
}

static func runUnmapList(args: [String]) async throws {
    guard let appleID = args.first else {
        throw RemsyncError.configInvalid(reason: "usage: unmap-list <apple-cal-id>")
    }
    let dbURL = ConfigStore.defaultURL()
        .deletingLastPathComponent()
        .appendingPathComponent("state.sqlite")
    let state = try StateStore(path: .file(dbURL))
    let deleted = try await state.write { db in
        try ListMappingRecord.deleteOne(db, key: appleID)
    }
    print(deleted ? "Removed mapping for \(appleID)" : "No mapping found for \(appleID)")
}
```

- [ ] **Step 2: Build**

Run: `swift build`
Expected: Compiles.

- [ ] **Step 3: Smoke test the new help text**

Run: `.build/debug/remsync help`
Expected: New commands appear in usage.

- [ ] **Step 4: Commit**

```bash
git add Sources/remsync-cli/main.swift
git commit -m "feat(cli): list-mapping management commands"
```

---

## Task 24: End-to-end smoke test against a real FamilyHub

**Files:**
- Create: `docs/superpowers/plans/phase-1-smoke-test-runbook.md`

No code in this task — it's a manual verification runbook that the developer follows after the build is green.

- [ ] **Step 1: Write the runbook**

```markdown
# Phase 1 Smoke Test Runbook

Verifies bidirectional non-recurring task sync against a real FamilyHub
running locally (or on the LAN). Run on the Mac that owns the Reminders
account you want to sync.

## Prerequisites

1. A running FamilyHub instance accessible from this Mac.
2. A Bearer token minted from the FamilyHub People page.
3. At least one FH list of kind `chores` or `general`.
4. At least one Apple Reminders list (any name).
5. Build: `swift build` succeeds in the remsync repo.

## Walkthrough

### 1. Bootstrap config + token

    .build/debug/remsync init
    # Wrote default config — edit base_url

Edit `~/Library/Application Support/remsync/config.yaml` and set
`familyhub.base_url` to your FH URL.

    .build/debug/remsync init
    # Enter FamilyHub bearer token (fh_…): <paste>
    # Token saved.

### 2. Verify connectivity

    .build/debug/remsync ping

Should print FH list count and contents. If it 401s, the token is wrong.

### 3. Inspect available lists on both sides

    .build/debug/remsync lists

You'll see Apple calendar IDs (UUIDs) and FH list IDs. Note one of each
to map together.

### 4. Create a mapping

    .build/debug/remsync map-list <apple-cal-id> task <fh-list-id>

### 5. Apple → FH direction

In the macOS Reminders app, create a new reminder titled "smoke test 1"
in the mapped list. Then:

    .build/debug/remsync sync

Open FamilyHub. The task should appear with title "smoke test 1".

### 6. FH → Apple direction

In FamilyHub, create a task "smoke test 2" in the mapped list. Then:

    .build/debug/remsync sync

Apple Reminders should now show "smoke test 2".

### 7. Edit on both sides (conflict)

- Edit "smoke test 1" in Apple to title "apple wins?"
- Edit "smoke test 1" in FH to title "fh wins"

    .build/debug/remsync sync

Both Apple and FH should now show "fh wins" (FamilyHub wins on conflict).

### 8. Completion

Check off "smoke test 2" in Apple. Run sync. FH should show it
completed. Uncheck it in FH; run sync; Apple should show open again.

### 9. Deletion

Delete "smoke test 1" in Apple. Run sync. FH should no longer have it.
Verify via `lists` or the FH UI.

## Troubleshooting

- **First sync prompts for Reminders access:** Grant it. Subsequent runs are silent.
- **Permission denied:** Open System Settings → Privacy & Security → Reminders. Toggle Terminal (or your shell's host) on.
- **401:** Token expired or wrong. Re-run `remsync init`.
- **No mappings shown:** You may have used the wrong Apple calendar UUID. Re-run `remsync lists` and copy carefully.
- **Reminder doesn't appear after sync:** Check `~/Library/Logs/remsync/` — but Phase 1 logs to os.Logger only; use Console.app filtering by subsystem `com.andavin.remsync`.
```

- [ ] **Step 2: Commit**

```bash
git add docs/superpowers/plans/phase-1-smoke-test-runbook.md
git commit -m "docs: Phase 1 smoke test runbook"
```

- [ ] **Step 3: Execute the runbook on the Mac Mini**

This step is performed by the human, not the agent. Each section above is a manual step to verify the sync actually works against a live FamilyHub. If any step fails, the failure points to a specific component to debug (HTTP for ping, persistence for status, EventKit for `sync`, etc.).

---

## Task 25: Final integration test — one-shot through SyncCoordinator with mock + in-memory FH

**Files:**
- Modify: `Tests/RemsyncCoreTests/SyncCoordinatorTests.swift`

Add a longer-running test that exercises Tasks 14, 16, 18, 20, 21 together with mock adapters and a sequence of operations.

- [ ] **Step 1: Append the test**

```swift
@Test func fullScenarioBidirectionalEditsAndCompletion() async throws {
    let state = try StateStore(path: .inMemory)
    let reminders = MockRemindersClient()
    reminders.calendars = [MockCalendar(id: "cal", title: "Cal")]
    let fh = InMemoryFamilyHubClient()

    let mapping = ListMappingRecord(
        appleCalendarID: "cal", appleCalendarTitle: "Cal", kind: .task,
        familyhubListID: 10, familyhubStoreID: nil,
        enabled: true, lastSyncedAt: nil)
    try await state.write { db in try mapping.insert(db) }

    let coordinator = SyncCoordinator(state: state, reminders: reminders, familyhub: fh)

    // Phase A: Apple-only item gets created
    _ = try await reminders.create(inCalendarID: "cal", draft: ReminderDraft(title: "A"))
    try await coordinator.runOnce()
    let phaseA = try await fh.tasks.list(listID: 10, includeCompleted: false)
    #expect(phaseA.contains { $0.title == "A" })

    // Phase B: edit on FH side
    var patch = FHTaskPatch()
    patch.title = "A-edited"
    patch.listId = 10
    _ = try await fh.tasks.update(id: phaseA.first!.id, patch: patch)
    try await coordinator.runOnce()
    let appleAfterB = try await reminders.reminders(inCalendarID: "cal", includeCompleted: false)
    #expect(appleAfterB.first?.draft.title == "A-edited")

    // Phase C: complete on Apple
    let appleID = appleAfterB.first!.id
    try await reminders.setCompleted(id: appleID, completed: true, date: Date())
    try await coordinator.runOnce()
    let phaseC = try await fh.tasks.list(listID: 10, includeCompleted: true)
    #expect(phaseC.first?.completedAt != nil)

    // Phase D: delete on Apple
    try await reminders.delete(id: appleID)
    try await coordinator.runOnce()
    let phaseD = try await fh.tasks.list(listID: 10, includeCompleted: true)
    #expect(phaseD.contains { $0.title == "A-edited" } == false)
}
```

- [ ] **Step 2: Run tests — expect pass**

Run: `swift test`
Expected: All tests pass.

- [ ] **Step 3: Commit**

```bash
git add Tests/RemsyncCoreTests/SyncCoordinatorTests.swift
git commit -m "test(sync): full bidirectional scenario through SyncCoordinator"
```

---

## Done — what you have after Phase 1

A working CLI tool that:

1. Loads YAML config + Keychain token
2. Connects to FamilyHub via Bearer auth
3. Maps Apple Reminders lists to FH task lists
4. Bidirectionally syncs non-recurring tasks (title, notes, due date, priority, completion)
5. Resolves conflicts per-field with FamilyHub winning ties
6. Handles all 8 identity cases (new on either side, deletes, double-deletes, etc.)

What's deferred to later phases (each gets its own plan):

- **Phase 2:** Recurring task handler, EKRecurrenceRule → RRULE import, single-occurrence/advance-on-completion semantics
- **Phase 3:** Grocery sync, the 4-hour sticky purchased window, store mapping
- **Phase 4:** Tag ingestion (hashtag parsing, tag entity creation, FH→Apple rename propagation)
- **Phase 5:** Initial reconciliation wizard (interactive matching of pre-existing items)
- **Phase 6:** Menu bar app, settings UI, mapping UI, status windows, launch-at-login

## Risks called out

- **TCC permission grant from CLI** identifies the parent shell (Terminal.app or your dev tool) rather than `remsync` itself. Phase 6's app bundle will get a proper per-bundle grant. For now, granting Reminders access to Terminal is the workaround.
- **`FamilyHubPatch` equality** in `FieldMapper.fhPatchFor` relies on the struct being `Equatable`; the `OptionalProperty` cases must implement `Equatable` correctly (they do via synthesis).
- **Manual GRDB writes from `actor StateStore`** are serialized; concurrent reads work but writes will queue. Family-scale data → no perf concern.
- **The recurrence skip** in `TaskListSyncStrategy` checks `fh.rrule != nil`; Phase 2 must remove the skip and route to a `RecurringTaskItemHandler`.
