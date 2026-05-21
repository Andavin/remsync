# remsync Phase 5: Menu Bar App + UI Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Wrap the headless `RemsyncCore` library in a native macOS menu bar app with SwiftUI windows for settings, mapping, reconciliation, and status. Add periodic + EventKit-notification-driven syncing, plus launch-at-login.

**Architecture:** A new Xcode project (`remsync-app`) generated via `xcodegen`, consuming `RemsyncCore` as a local Swift Package dependency. The CLI target stays in SPM as a debug tool. The app is `LSUIElement = YES` (menu bar only, no dock), runs a `SyncCoordinator` in the background with a periodic timer plus an `EKEventStoreChangedNotification` observer, and exposes four SwiftUI windows via `NSStatusItem` menu.

**Tech Stack:** Same as Phases 1–4 + AppKit (`NSStatusItem`), SwiftUI, `ServiceManagement` (`SMAppService`), `xcodegen` for project generation. macOS 14+ target.

**Reference:** `docs/superpowers/specs/2026-05-19-remsync-design.md` §9, §11.

**Prerequisite:** Phase 4 complete and passing. `brew install xcodegen` available.

---

## Phase 5 Scope

**Included:** Xcode app target via `xcodegen`, Info.plist + entitlements, `NSStatusItem` menu bar with status icon and menu, four SwiftUI windows (Settings, Mapping, Reconciliation, Status), `AppContainer` for dependency injection, `SyncRunner` (periodic + notification-driven), `LaunchAtLoginManager` (`SMAppService.mainApp`), onboarding flow.

**Out of scope:** Webhook listener for FH push events, Calendar event sync, App Store distribution, notarization.

## File Structure Changes

```
remsync/
├── project.yml                          — NEW: xcodegen config
├── App/
│   ├── Info.plist                       — NEW
│   ├── remsync.entitlements             — NEW (App Sandbox: NO)
│   ├── Resources/
│   │   └── Assets.xcassets               — NEW (menu bar icons)
│   └── Sources/
│       ├── RemsyncApp.swift             — NEW: @main SwiftUI App
│       ├── AppContainer.swift           — NEW: DI container
│       ├── AppState.swift                — NEW: ObservableObject
│       ├── MenuBar/
│       │   ├── StatusBarController.swift  — NEW: NSStatusItem owner
│       │   └── StatusIcon.swift           — NEW: idle/syncing/error states
│       ├── Sync/
│       │   ├── SyncRunner.swift            — NEW: timer + EK notif
│       │   └── LaunchAtLoginManager.swift  — NEW
│       ├── Onboarding/
│       │   └── OnboardingView.swift         — NEW
│       ├── Settings/
│       │   └── SettingsView.swift           — NEW
│       ├── Mapping/
│       │   ├── MappingView.swift            — NEW
│       │   └── MappingRowEditor.swift       — NEW
│       ├── Reconciliation/
│       │   ├── ReconciliationView.swift     — NEW
│       │   └── ReconciliationRow.swift      — NEW
│       └── Status/
│           └── StatusView.swift             — NEW
```

---

## Task 1: Xcode project via xcodegen

**Files:**
- Create: `project.yml`
- Create: `App/Info.plist`
- Create: `App/remsync.entitlements`
- Create: `App/Resources/Assets.xcassets/Contents.json`
- Create: `App/Resources/Assets.xcassets/AppIcon.appiconset/Contents.json`

- [ ] **Step 1: Write `project.yml`**

```yaml
name: remsync-app
options:
  bundleIdPrefix: com.andavin
  deploymentTarget:
    macOS: "14.0"
  createIntermediateGroups: true

settings:
  base:
    SWIFT_VERSION: "6.0"
    MACOSX_DEPLOYMENT_TARGET: "14.0"
    PRODUCT_BUNDLE_IDENTIFIER: com.andavin.remsync
    GENERATE_INFOPLIST_FILE: NO
    INFOPLIST_FILE: App/Info.plist
    CODE_SIGN_STYLE: Manual
    CODE_SIGN_IDENTITY: "-"   # ad-hoc (unsigned)
    CODE_SIGNING_REQUIRED: NO
    CODE_SIGNING_ALLOWED: NO

packages:
  RemsyncCore:
    path: .

targets:
  remsync-app:
    type: application
    platform: macOS
    sources:
      - App/Sources
    resources:
      - App/Resources
    info:
      path: App/Info.plist
    settings:
      base:
        CODE_SIGN_ENTITLEMENTS: App/remsync.entitlements
    dependencies:
      - package: RemsyncCore
        product: RemsyncCore
```

- [ ] **Step 2: Write `App/Info.plist`**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>CFBundleDevelopmentRegion</key>
  <string>en</string>
  <key>CFBundleExecutable</key>
  <string>$(EXECUTABLE_NAME)</string>
  <key>CFBundleIdentifier</key>
  <string>$(PRODUCT_BUNDLE_IDENTIFIER)</string>
  <key>CFBundleInfoDictionaryVersion</key>
  <string>6.0</string>
  <key>CFBundleName</key>
  <string>$(PRODUCT_NAME)</string>
  <key>CFBundleDisplayName</key>
  <string>remsync</string>
  <key>CFBundlePackageType</key>
  <string>APPL</string>
  <key>CFBundleShortVersionString</key>
  <string>0.5.0</string>
  <key>CFBundleVersion</key>
  <string>1</string>
  <key>LSMinimumSystemVersion</key>
  <string>14.0</string>
  <key>LSUIElement</key>
  <true/>
  <key>NSRemindersFullAccessUsageDescription</key>
  <string>remsync needs access to your Reminders to keep them in sync with FamilyHub.</string>
  <key>NSHumanReadableCopyright</key>
  <string>Personal use only.</string>
</dict>
</plist>
```

- [ ] **Step 3: Write `App/remsync.entitlements`**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>com.apple.security.app-sandbox</key>
  <false/>
</dict>
</plist>
```

Sandbox is **off** because we need to write to `~/Library/Application Support/remsync/`. This means no App Store distribution, which is fine for personal use.

- [ ] **Step 4: Write minimal asset catalog**

`App/Resources/Assets.xcassets/Contents.json`:

```json
{ "info": { "author": "xcode", "version": 1 } }
```

`App/Resources/Assets.xcassets/AppIcon.appiconset/Contents.json`:

```json
{
  "images": [
    { "idiom": "mac", "size": "16x16", "scale": "1x" },
    { "idiom": "mac", "size": "16x16", "scale": "2x" },
    { "idiom": "mac", "size": "32x32", "scale": "1x" },
    { "idiom": "mac", "size": "32x32", "scale": "2x" },
    { "idiom": "mac", "size": "128x128", "scale": "1x" },
    { "idiom": "mac", "size": "128x128", "scale": "2x" },
    { "idiom": "mac", "size": "256x256", "scale": "1x" },
    { "idiom": "mac", "size": "256x256", "scale": "2x" },
    { "idiom": "mac", "size": "512x512", "scale": "1x" },
    { "idiom": "mac", "size": "512x512", "scale": "2x" }
  ],
  "info": { "author": "xcode", "version": 1 }
}
```

(No PNGs included; you can add them later. Without them Xcode will warn but build fine.)

- [ ] **Step 5: Generate the project and verify it builds**

Run: `xcodegen generate`
Expected: Creates `remsync-app.xcodeproj`.

Run: `xcodebuild -project remsync-app.xcodeproj -scheme remsync-app -configuration Debug -derivedDataPath build`
Expected: Build fails because `App/Sources` is empty. That's fine for this task.

- [ ] **Step 6: Add a placeholder source so the build succeeds**

Create `App/Sources/Placeholder.swift`:

```swift
// Placeholder until Task 2 adds the real entry point.
import Foundation
```

Re-run: `xcodebuild -project remsync-app.xcodeproj -scheme remsync-app -configuration Debug -derivedDataPath build`
Expected: Build succeeds (with the warning about missing `@main`).

- [ ] **Step 7: Commit**

```bash
git add project.yml App/Info.plist App/remsync.entitlements App/Resources App/Sources
git commit -m "feat(app): xcodegen project skeleton + Info.plist + entitlements (sandbox off)"
```

Also add `remsync-app.xcodeproj` to `.gitignore` (it's generated):

```bash
echo "remsync-app.xcodeproj/" >> .gitignore
git add .gitignore
git commit -m "chore: ignore generated xcodeproj"
```

---

## Task 2: AppContainer + RemsyncApp entry

**Files:**
- Create: `App/Sources/AppContainer.swift`
- Create: `App/Sources/AppState.swift`
- Create: `App/Sources/RemsyncApp.swift`
- Delete: `App/Sources/Placeholder.swift`

- [ ] **Step 1: Implement `AppContainer.swift`**

```swift
import Foundation
import RemsyncCore

/// Owns shared services. Constructed once at app launch and passed via @Environment.
@MainActor
public final class AppContainer: ObservableObject {
    public let state: StateStore
    public let reminders: RemindersClient
    public let keychain: KeychainTokenStore
    public let configURL: URL
    @Published public var config: Config?
    @Published public var lastError: String?
    @Published public var familyhubClient: FamilyHubClient?

    public init() {
        let dir = ConfigStore.defaultURL().deletingLastPathComponent()
        try? FileManager.default.createDirectory(at: dir, withIntermediateDirectories: true)
        self.configURL = ConfigStore.defaultURL()
        do {
            self.state = try StateStore(path: .file(dir.appendingPathComponent("state.sqlite")))
        } catch {
            fatalError("Could not open state.sqlite: \(error)")
        }
        self.reminders = EventKitRemindersClient()
        self.keychain = KeychainTokenStore()
        if FileManager.default.fileExists(atPath: configURL.path) {
            self.config = try? ConfigStore.load(from: configURL)
        }
        if let cfg = self.config,
           let token = try? keychain.token(for: cfg.familyhub.bearerTokenKeychainID) {
            self.familyhubClient = FamilyHubHTTPClient(
                baseURL: cfg.familyhub.baseURL, tokenProvider: { token })
        }
    }

    public func saveConfig(_ cfg: Config) throws {
        try ConfigStore.save(cfg, to: configURL)
        self.config = cfg
        rebuildFamilyHubClient()
    }

    public func saveToken(_ token: String) throws {
        guard let cfg = config else { throw RemsyncError.configInvalid(reason: "no config") }
        try keychain.setToken(token, for: cfg.familyhub.bearerTokenKeychainID)
        rebuildFamilyHubClient()
    }

    private func rebuildFamilyHubClient() {
        guard let cfg = config,
              let token = try? keychain.token(for: cfg.familyhub.bearerTokenKeychainID)
        else {
            self.familyhubClient = nil
            return
        }
        self.familyhubClient = FamilyHubHTTPClient(
            baseURL: cfg.familyhub.baseURL, tokenProvider: { token })
    }
}
```

- [ ] **Step 2: Implement `AppState.swift`**

```swift
import Foundation
import RemsyncCore

@MainActor
public final class AppState: ObservableObject {
    public enum SyncIcon { case idle, syncing, success, partial, error }
    @Published public var icon: SyncIcon = .idle
    @Published public var lastSyncAt: Date?
    @Published public var lastSyncSummary: String = "Not yet synced"
    @Published public var recentErrors: [String] = []
    @Published public var recentWarnings: [String] = []
    @Published public var isOnboardingNeeded: Bool = true

    public init() {}

    public func recordSuccess(summary: String) {
        icon = recentErrors.isEmpty && recentWarnings.isEmpty ? .success : .partial
        lastSyncAt = Date()
        lastSyncSummary = summary
    }

    public func recordError(_ message: String) {
        icon = .error
        recentErrors.insert(message, at: 0)
        if recentErrors.count > 50 { recentErrors.removeLast() }
    }

    public func recordWarning(_ message: String) {
        if icon == .success { icon = .partial }
        recentWarnings.insert(message, at: 0)
        if recentWarnings.count > 50 { recentWarnings.removeLast() }
    }
}
```

- [ ] **Step 3: Implement `RemsyncApp.swift`**

```swift
import SwiftUI
import RemsyncCore

@main
struct RemsyncApp: App {
    @StateObject private var container = AppContainer()
    @StateObject private var appState = AppState()
    @NSApplicationDelegateAdaptor(StatusBarController.self) private var statusBar

    var body: some Scene {
        // Hidden Settings scene so cmd-, opens our Settings view.
        Settings {
            SettingsView()
                .environmentObject(container)
                .environmentObject(appState)
        }
    }
}
```

- [ ] **Step 4: Add a stub `StatusBarController`**

Create `App/Sources/MenuBar/StatusBarController.swift`:

```swift
import AppKit

final class StatusBarController: NSObject, NSApplicationDelegate {
    func applicationDidFinishLaunching(_ notification: Notification) {
        // populated in Task 3
    }
}
```

Delete `App/Sources/Placeholder.swift`. Re-run `xcodegen generate` (or it picks up new files automatically because of `sources: [App/Sources]`).

- [ ] **Step 5: Build**

Run: `xcodebuild -project remsync-app.xcodeproj -scheme remsync-app -configuration Debug -derivedDataPath build`
Expected: Build succeeds, produces `build/Build/Products/Debug/remsync-app.app`.

- [ ] **Step 6: Commit**

```bash
git add App/Sources/AppContainer.swift App/Sources/AppState.swift \
        App/Sources/RemsyncApp.swift App/Sources/MenuBar/StatusBarController.swift
git rm App/Sources/Placeholder.swift
git commit -m "feat(app): AppContainer + AppState + RemsyncApp entry point"
```

---

## Task 3: NSStatusItem menu bar

**Files:**
- Modify: `App/Sources/MenuBar/StatusBarController.swift`
- Create: `App/Sources/MenuBar/StatusIcon.swift`

- [ ] **Step 1: Implement `StatusIcon.swift`**

```swift
import AppKit

enum StatusIconState {
    case idle, syncing, success, partial, error

    /// SF Symbol name + tint hint.
    var sfSymbol: String {
        switch self {
        case .idle:    return "arrow.triangle.2.circlepath"
        case .syncing: return "arrow.triangle.2.circlepath.circle"
        case .success: return "checkmark.circle"
        case .partial: return "exclamationmark.triangle"
        case .error:   return "xmark.octagon"
        }
    }
}

enum StatusIcon {
    static func image(for state: StatusIconState) -> NSImage? {
        let img = NSImage(systemSymbolName: state.sfSymbol, accessibilityDescription: "remsync")
        img?.isTemplate = (state == .idle || state == .syncing)
        return img
    }
}
```

- [ ] **Step 2: Implement `StatusBarController.swift`**

```swift
import AppKit
import SwiftUI
import RemsyncCore

@MainActor
final class StatusBarController: NSObject, NSApplicationDelegate, ObservableObject {
    private var statusItem: NSStatusItem?
    let container = AppContainer()
    let appState = AppState()

    private var settingsWindow: NSWindow?
    private var mappingWindow: NSWindow?
    private var statusWindow: NSWindow?
    private var reconciliationWindow: NSWindow?
    private var onboardingWindow: NSWindow?

    func applicationDidFinishLaunching(_ notification: Notification) {
        statusItem = NSStatusBar.system.statusItem(withLength: NSStatusItem.variableLength)
        statusItem?.button?.image = StatusIcon.image(for: .idle)
        buildMenu()

        // Onboarding gate: if no config or no token, show onboarding.
        let needsOnboarding = container.config == nil
            || container.familyhubClient == nil
        if needsOnboarding {
            showOnboarding()
        }
    }

    func updateIcon(_ state: StatusIconState) {
        statusItem?.button?.image = StatusIcon.image(for: state)
    }

    private func buildMenu() {
        let menu = NSMenu()

        let statusItemEntry = NSMenuItem(title: "Last sync: never",
                                          action: nil, keyEquivalent: "")
        statusItemEntry.isEnabled = false
        menu.addItem(statusItemEntry)

        menu.addItem(NSMenuItem.separator())

        menu.addItem(.init(title: "Sync now",
                            action: #selector(syncNow), keyEquivalent: "s"))
        menu.addItem(NSMenuItem.separator())

        menu.addItem(.init(title: "Mappings…", action: #selector(showMapping), keyEquivalent: ""))
        menu.addItem(.init(title: "Reconcile…", action: #selector(showReconciliation), keyEquivalent: ""))
        menu.addItem(.init(title: "Status…", action: #selector(showStatus), keyEquivalent: ""))
        menu.addItem(.init(title: "Settings…", action: #selector(showSettings), keyEquivalent: ","))

        menu.addItem(NSMenuItem.separator())
        menu.addItem(.init(title: "Quit remsync", action: #selector(quit), keyEquivalent: "q"))

        for item in menu.items where item.action != nil { item.target = self }
        statusItem?.menu = menu
    }

    @objc func syncNow() {
        // Wired in Task 9 (SyncRunner)
        Log.cli.info("syncNow tapped")
    }
    @objc func showSettings() { openWindow(\.settingsWindow, title: "remsync — Settings",
                                            content: AnyView(SettingsView()
                                                .environmentObject(container)
                                                .environmentObject(appState))) }
    @objc func showMapping() { openWindow(\.mappingWindow, title: "remsync — Mappings",
                                          content: AnyView(MappingView()
                                              .environmentObject(container)
                                              .environmentObject(appState))) }
    @objc func showReconciliation() { openWindow(\.reconciliationWindow,
                                                  title: "remsync — Reconciliation",
                                                  content: AnyView(ReconciliationView()
                                                      .environmentObject(container)
                                                      .environmentObject(appState))) }
    @objc func showStatus() { openWindow(\.statusWindow, title: "remsync — Status",
                                          content: AnyView(StatusView()
                                              .environmentObject(appState))) }
    @objc func quit() { NSApplication.shared.terminate(nil) }

    private func showOnboarding() {
        openWindow(\.onboardingWindow, title: "Welcome to remsync",
                    content: AnyView(OnboardingView { [weak self] in
                        self?.onboardingWindow?.close()
                        self?.onboardingWindow = nil
                    }.environmentObject(container).environmentObject(appState)))
    }

    private func openWindow(_ kp: ReferenceWritableKeyPath<StatusBarController, NSWindow?>,
                            title: String, content: AnyView) {
        if let w = self[keyPath: kp] {
            w.makeKeyAndOrderFront(nil); NSApp.activate(ignoringOtherApps: true); return
        }
        let hosting = NSHostingController(rootView: content)
        let window = NSWindow(contentViewController: hosting)
        window.title = title
        window.setContentSize(NSSize(width: 720, height: 480))
        window.styleMask = [.titled, .closable, .resizable, .miniaturizable]
        window.center()
        window.isReleasedWhenClosed = false
        self[keyPath: kp] = window
        window.makeKeyAndOrderFront(nil)
        NSApp.activate(ignoringOtherApps: true)
    }
}
```

- [ ] **Step 3: Add empty stubs for the SwiftUI windows (real impl in later tasks)**

Create the following files with placeholders so the project compiles:

`App/Sources/Settings/SettingsView.swift`:

```swift
import SwiftUI
struct SettingsView: View {
    var body: some View { Text("Settings — implemented in Task 4").padding() }
}
```

`App/Sources/Mapping/MappingView.swift`:

```swift
import SwiftUI
struct MappingView: View {
    var body: some View { Text("Mapping — implemented in Task 5").padding() }
}
```

`App/Sources/Reconciliation/ReconciliationView.swift`:

```swift
import SwiftUI
struct ReconciliationView: View {
    var body: some View { Text("Reconciliation — implemented in Task 6").padding() }
}
```

`App/Sources/Status/StatusView.swift`:

```swift
import SwiftUI
struct StatusView: View {
    var body: some View { Text("Status — implemented in Task 7").padding() }
}
```

`App/Sources/Onboarding/OnboardingView.swift`:

```swift
import SwiftUI
struct OnboardingView: View {
    let onDone: () -> Void
    var body: some View {
        VStack {
            Text("Onboarding — implemented in Task 10").padding()
            Button("Dismiss") { onDone() }
        }
    }
}
```

- [ ] **Step 4: Run xcodegen + build**

Run: `xcodegen generate`
Run: `xcodebuild -project remsync-app.xcodeproj -scheme remsync-app -configuration Debug -derivedDataPath build`
Expected: Build succeeds.

- [ ] **Step 5: Manual smoke test**

Run `open build/Build/Products/Debug/remsync-app.app`. The menu bar should show the remsync icon. Clicking it shows the menu with all entries. Clicking each shows the stub window.

- [ ] **Step 6: Commit**

```bash
git add App/Sources/MenuBar/ App/Sources/Settings/ App/Sources/Mapping/ \
        App/Sources/Reconciliation/ App/Sources/Status/ App/Sources/Onboarding/
git commit -m "feat(app): NSStatusItem menu bar + window stubs"
```

---

## Task 4: SettingsView

**Files:**
- Modify: `App/Sources/Settings/SettingsView.swift`

- [ ] **Step 1: Implement `SettingsView.swift`**

```swift
import SwiftUI
import RemsyncCore

struct SettingsView: View {
    @EnvironmentObject var container: AppContainer
    @EnvironmentObject var appState: AppState

    @State private var baseURL: String = ""
    @State private var token: String = ""
    @State private var intervalSeconds: Int = 30
    @State private var enableNotifications: Bool = true
    @State private var pingResult: String = ""

    var body: some View {
        Form {
            Section("FamilyHub") {
                TextField("Base URL", text: $baseURL,
                          prompt: Text("https://familyhub.example.lan"))
                SecureField("Bearer token (fh_…)", text: $token)
                HStack {
                    Button("Test connection") { Task { await testConnection() } }
                    Text(pingResult).foregroundStyle(pingResult.hasPrefix("✓") ? .green : .red)
                }
            }
            Section("Sync") {
                Stepper(value: $intervalSeconds, in: 15...600, step: 15) {
                    Text("Interval: \(intervalSeconds) seconds")
                }
                Toggle("React to Apple Reminders changes immediately",
                       isOn: $enableNotifications)
            }
            Section {
                HStack {
                    Spacer()
                    Button("Save") { save() }.keyboardShortcut(.return)
                }
            }
        }
        .padding()
        .frame(minWidth: 480, minHeight: 320)
        .onAppear { load() }
    }

    private func load() {
        if let cfg = container.config {
            baseURL = cfg.familyhub.baseURL.absoluteString
            intervalSeconds = cfg.sync.intervalSeconds
            enableNotifications = cfg.sync.enableEventKitNotifications
            token = (try? container.keychain.token(for: cfg.familyhub.bearerTokenKeychainID)) ?? ""
        } else {
            let d = Config.defaultValues
            baseURL = d.familyhub.baseURL.absoluteString
            intervalSeconds = d.sync.intervalSeconds
            enableNotifications = d.sync.enableEventKitNotifications
        }
    }

    private func save() {
        guard let url = URL(string: baseURL) else {
            pingResult = "✗ invalid URL"; return
        }
        let cfg = Config(
            familyhub: .init(baseURL: url, bearerTokenKeychainID: "remsync.familyhub.token"),
            sync: .init(intervalSeconds: intervalSeconds, enableEventKitNotifications: enableNotifications),
            logging: .init(level: container.config?.logging.level ?? .info,
                           file: container.config?.logging.file ?? "~/Library/Logs/remsync/remsync.log"))
        do {
            try container.saveConfig(cfg)
            if !token.isEmpty {
                try container.saveToken(token)
            }
            pingResult = "✓ saved"
        } catch {
            pingResult = "✗ \(error.localizedDescription)"
        }
    }

    private func testConnection() async {
        guard let url = URL(string: baseURL), !token.isEmpty else {
            pingResult = "✗ enter URL and token first"; return
        }
        let client = FamilyHubHTTPClient(baseURL: url, tokenProvider: { token })
        do {
            let lists = try await client.lists.list()
            pingResult = "✓ \(lists.count) lists"
        } catch {
            pingResult = "✗ \(error.localizedDescription)"
        }
    }
}
```

- [ ] **Step 2: Run xcodegen + build + smoke test**

Open the app, click menu → Settings, enter URL + token, click Test connection. Should report list count from your FH.

- [ ] **Step 3: Commit**

```bash
git add App/Sources/Settings/SettingsView.swift
git commit -m "feat(app): SettingsView — URL/token entry + ping"
```

---

## Task 5: MappingView

**Files:**
- Modify: `App/Sources/Mapping/MappingView.swift`
- Create: `App/Sources/Mapping/MappingRowEditor.swift`

- [ ] **Step 1: Implement `MappingView.swift`**

```swift
import SwiftUI
import RemsyncCore

struct MappingView: View {
    @EnvironmentObject var container: AppContainer
    @EnvironmentObject var appState: AppState
    @State private var appleLists: [ReminderCalendar] = []
    @State private var fhLists: [FHList] = []
    @State private var fhStores: [FHStore] = []
    @State private var mappings: [ListMappingRecord] = []
    @State private var loading = true
    @State private var error: String?

    var body: some View {
        VStack(alignment: .leading) {
            if loading { ProgressView() }
            if let e = error { Text(e).foregroundStyle(.red) }
            Table(appleLists, columns: {
                TableColumn("Apple list") { c in Text(c.title) }
                TableColumn("Sync as") { c in
                    Picker("", selection: kindBinding(for: c)) {
                        Text("Skip").tag(MappingKind.skip)
                        Text("Tasks").tag(MappingKind.task)
                        Text("Grocery").tag(MappingKind.grocery)
                    }
                    .labelsHidden()
                }
                TableColumn("Target") { c in
                    targetPicker(for: c)
                }
                TableColumn("Last sync") { c in
                    if let m = mapping(for: c.id), let d = m.lastSyncedAt {
                        Text(d.formatted(date: .abbreviated, time: .shortened))
                    } else {
                        Text("—")
                    }
                }
            })
            HStack {
                Button("Refresh") { Task { await load() } }
                Spacer()
                Text("Changes save automatically.")
                    .font(.caption).foregroundStyle(.secondary)
            }
        }
        .padding()
        .task { await load() }
    }

    enum MappingKind: Hashable { case skip, task, grocery }

    private func kindBinding(for cal: ReminderCalendar) -> Binding<MappingKind> {
        Binding(
            get: {
                guard let m = mapping(for: cal.id) else { return .skip }
                return m.kind == .task ? .task : .grocery
            },
            set: { newValue in
                Task { await setMapping(for: cal, kind: newValue, target: nil) }
            }
        )
    }

    @ViewBuilder
    private func targetPicker(for cal: ReminderCalendar) -> some View {
        let current = mapping(for: cal.id)
        switch current?.kind {
        case .task:
            Picker("", selection: Binding(
                get: { current?.familyhubListID ?? 0 },
                set: { id in Task { await setMapping(for: cal, kind: .task, target: id) } }
            )) {
                ForEach(fhLists.filter { $0.kind != .grocery }, id: \.id) {
                    Text($0.name).tag($0.id)
                }
            }.labelsHidden()
        case .grocery:
            Picker("", selection: Binding(
                get: { current?.familyhubStoreID ?? 0 },
                set: { id in Task { await setMapping(for: cal, kind: .grocery, target: id) } }
            )) {
                Text("Any Store").tag(0)
                ForEach(fhStores, id: \.id) {
                    Text("\($0.emoji) \($0.name)").tag($0.id)
                }
            }.labelsHidden()
        default:
            Text("—").foregroundStyle(.secondary)
        }
    }

    private func mapping(for appleID: String) -> ListMappingRecord? {
        mappings.first(where: { $0.appleCalendarID == appleID })
    }

    private func load() async {
        loading = true
        error = nil
        do {
            appleLists = try await container.reminders.calendars()
            if let fh = container.familyhubClient {
                async let listsAsync = fh.lists.list()
                async let storesAsync = fh.stores.list()
                fhLists = try await listsAsync
                fhStores = try await storesAsync
            } else {
                fhLists = []; fhStores = []
                error = "Configure FamilyHub URL + token in Settings."
            }
            mappings = try await container.state.read { db in
                try ListMappingRecord.fetchAll(db)
            }
        } catch {
            self.error = error.localizedDescription
        }
        loading = false
    }

    private func setMapping(for cal: ReminderCalendar, kind: MappingKind, target: Int?) async {
        do {
            switch kind {
            case .skip:
                try await container.state.write { db in
                    _ = try ListMappingRecord.deleteOne(db, key: cal.id)
                }
            case .task:
                let listID = target ?? fhLists.first(where: { $0.kind != .grocery })?.id ?? 0
                let row = ListMappingRecord(
                    appleCalendarID: cal.id, appleCalendarTitle: cal.title,
                    kind: .task, familyhubListID: listID == 0 ? nil : listID,
                    familyhubStoreID: nil, enabled: true, lastSyncedAt: nil)
                if listID != 0 {
                    try await container.state.write { db in
                        _ = try ListMappingRecord.deleteOne(db, key: cal.id)
                        try row.insert(db)
                    }
                }
            case .grocery:
                let storeID = target.flatMap { $0 == 0 ? nil : $0 }
                let row = ListMappingRecord(
                    appleCalendarID: cal.id, appleCalendarTitle: cal.title,
                    kind: .grocery, familyhubListID: nil, familyhubStoreID: storeID,
                    enabled: true, lastSyncedAt: nil)
                try await container.state.write { db in
                    _ = try ListMappingRecord.deleteOne(db, key: cal.id)
                    try row.insert(db)
                }
            }
            await load()
        } catch {
            self.error = error.localizedDescription
        }
    }
}
```

- [ ] **Step 2: Implement `MappingRowEditor.swift` as a placeholder for extracted row logic**

For Phase 5 we keep the row logic inline in `MappingView` since SwiftUI's `Table` already handles it. The file stays as a stub for now:

```swift
import SwiftUI
// Reserved for future row-extraction refactor.
```

- [ ] **Step 3: Build + manual smoke test**

Open Mappings window. Verify Apple lists appear, FH lists/stores load, kind picker works, target picker shows appropriate options, mapping changes persist (close + reopen the window — values stick).

- [ ] **Step 4: Commit**

```bash
git add App/Sources/Mapping/
git commit -m "feat(app): MappingView — Apple-list ↔ FH target table with kind/target pickers"
```

---

## Task 6: ReconciliationView

**Files:**
- Modify: `App/Sources/Reconciliation/ReconciliationView.swift`
- Create: `App/Sources/Reconciliation/ReconciliationRow.swift`

This is the spec §7 wizard: for each mapped Apple list with prior content, show a side-by-side review.

- [ ] **Step 1: Implement `ReconciliationRow.swift`**

```swift
import Foundation
import RemsyncCore

enum ReconciliationAction: String, Sendable {
    case linkBoth = "Link"
    case appleOnly = "Apple → FH"
    case fhOnly = "FH → Apple"
    case skip = "Skip"
}

/// One row in the reconciliation table. Either side may be empty, but at
/// least one must be present.
struct ReconciliationRow: Identifiable {
    let id = UUID()
    var apple: Reminder?
    var familyhub: FHTaskOrGrocery?
    var chosen: ReconciliationAction = .skip
}

enum FHTaskOrGrocery {
    case task(FHTask)
    case grocery(FHGroceryItem)
    var displayTitle: String {
        switch self {
        case .task(let t): return t.title
        case .grocery(let g): return g.name
        }
    }
}
```

- [ ] **Step 2: Implement `ReconciliationView.swift`**

```swift
import SwiftUI
import RemsyncCore

struct ReconciliationView: View {
    @EnvironmentObject var container: AppContainer
    @State private var mappings: [ListMappingRecord] = []
    @State private var selectedMapping: ListMappingRecord?
    @State private var rows: [ReconciliationRow] = []
    @State private var loading = false
    @State private var error: String?
    @State private var applying = false

    var body: some View {
        HSplitView {
            VStack(alignment: .leading) {
                Text("Mapped lists").font(.headline)
                List(mappings, id: \.appleCalendarID, selection: $selectedMapping) { m in
                    Text(m.appleCalendarTitle).tag(m as ListMappingRecord?)
                }
            }.padding().frame(minWidth: 220)

            VStack {
                if let m = selectedMapping {
                    Text("Reconciling: \(m.appleCalendarTitle)").font(.headline)
                    if loading { ProgressView() }
                    if let e = error { Text(e).foregroundStyle(.red) }
                    Table(rows) {
                        TableColumn("Apple") { row in
                            Text(row.apple?.draft.title ?? "—").foregroundStyle(row.apple == nil ? .secondary : .primary)
                        }
                        TableColumn("FamilyHub") { row in
                            Text(row.familyhub?.displayTitle ?? "—").foregroundStyle(row.familyhub == nil ? .secondary : .primary)
                        }
                        TableColumn("Action") { row in
                            Picker("", selection: bindingFor(row)) {
                                if row.apple != nil && row.familyhub != nil {
                                    Text("Link").tag(ReconciliationAction.linkBoth)
                                }
                                if row.apple != nil {
                                    Text("Apple → FH").tag(ReconciliationAction.appleOnly)
                                }
                                if row.familyhub != nil {
                                    Text("FH → Apple").tag(ReconciliationAction.fhOnly)
                                }
                                Text("Skip").tag(ReconciliationAction.skip)
                            }.labelsHidden()
                        }
                    }
                    HStack {
                        Button("Apply") { Task { await apply() } }.disabled(applying)
                        Button("Refresh") { Task { await loadRows() } }
                        Spacer()
                    }.padding()
                } else {
                    Text("Select a mapping to reconcile.").foregroundStyle(.secondary)
                }
            }.padding().frame(minWidth: 600)
        }
        .task { await loadMappings() }
        .onChange(of: selectedMapping) { _, _ in Task { await loadRows() } }
    }

    private func bindingFor(_ row: ReconciliationRow) -> Binding<ReconciliationAction> {
        Binding(
            get: { rows.first(where: { $0.id == row.id })?.chosen ?? .skip },
            set: { newValue in
                if let idx = rows.firstIndex(where: { $0.id == row.id }) {
                    rows[idx].chosen = newValue
                }
            }
        )
    }

    private func loadMappings() async {
        do {
            mappings = try await container.state.read { db in
                try ListMappingRecord.fetchAll(db)
            }
        } catch {
            self.error = error.localizedDescription
        }
    }

    private func loadRows() async {
        guard let m = selectedMapping, let fh = container.familyhubClient else {
            rows = []; return
        }
        loading = true; error = nil
        do {
            let appleItems = try await container.reminders.reminders(
                inCalendarID: m.appleCalendarID, includeCompleted: true)
            var fhItems: [FHTaskOrGrocery] = []
            switch m.kind {
            case .task:
                let ts = try await fh.tasks.list(listID: m.familyhubListID, includeCompleted: true)
                fhItems = ts.map { .task($0) }
            case .grocery:
                let gs = try await fh.grocery.list(storeId: m.familyhubStoreID, includePurchased: true)
                fhItems = gs.map { .grocery($0) }
            }
            var built: [ReconciliationRow] = []
            for a in appleItems { built.append(.init(apple: a, familyhub: nil)) }
            for f in fhItems { built.append(.init(apple: nil, familyhub: f)) }
            rows = built
        } catch {
            self.error = error.localizedDescription
        }
        loading = false
    }

    private func apply() async {
        // For Phase 5 MVP: clear all existing mappings for this list, then
        // create per-row according to the chosen action by running a single
        // sync pass that respects the user's intent. Detailed link/apple-only/
        // fh-only handling is deferred to Phase 5.1 — for now, "skip" leaves
        // both sides untouched and the SyncCoordinator will see "bothNoMapping"
        // and emit a warning. Other actions delete one side as needed.
        applying = true; error = nil
        do {
            guard let mapping = selectedMapping else { return }
            switch mapping.kind {
            case .task:
                for row in rows {
                    try await applyTaskRow(row, mapping: mapping)
                }
            case .grocery:
                for row in rows {
                    try await applyGroceryRow(row, mapping: mapping)
                }
            }
            await loadRows()
        } catch {
            self.error = error.localizedDescription
        }
        applying = false
    }

    private func applyTaskRow(_ row: ReconciliationRow, mapping: ListMappingRecord) async throws {
        guard let fh = container.familyhubClient else { return }
        switch row.chosen {
        case .skip:
            break
        case .appleOnly:
            // Delete FH side if present
            if case .task(let t)? = row.familyhub {
                try await fh.tasks.delete(id: t.id)
            }
        case .fhOnly:
            // Delete Apple side if present
            if let a = row.apple { try await container.reminders.delete(id: a.id) }
        case .linkBoth:
            // No-op here — the next sync pass will pair them by content.
            // For deterministic linking, an explicit "create mapping row" would
            // be required; we accept best-effort for v1.
            break
        }
    }

    private func applyGroceryRow(_ row: ReconciliationRow, mapping: ListMappingRecord) async throws {
        guard let fh = container.familyhubClient else { return }
        switch row.chosen {
        case .skip: break
        case .appleOnly:
            if case .grocery(let g)? = row.familyhub {
                try await fh.grocery.delete(id: g.id)
            }
        case .fhOnly:
            if let a = row.apple { try await container.reminders.delete(id: a.id) }
        case .linkBoth: break
        }
    }
}
```

- [ ] **Step 3: Build + manual smoke test**

Open Reconciliation window. Select a mapped list with pre-existing items. Side-by-side rows appear. Choose actions, click Apply. Verify the chosen Apple/FH-side deletions actually occur.

- [ ] **Step 4: Commit**

```bash
git add App/Sources/Reconciliation/
git commit -m "feat(app): ReconciliationView — side-by-side review per mapped list"
```

---

## Task 7: StatusView

**Files:**
- Modify: `App/Sources/Status/StatusView.swift`

- [ ] **Step 1: Implement `StatusView.swift`**

```swift
import SwiftUI
import RemsyncCore

struct StatusView: View {
    @EnvironmentObject var appState: AppState

    var body: some View {
        TabView {
            VStack(alignment: .leading) {
                HStack {
                    Image(systemName: iconName(appState.icon))
                    Text(summaryText)
                }.font(.headline).padding(.bottom, 4)
                Text("Last sync: " + (appState.lastSyncAt?.formatted(date: .abbreviated, time: .standard) ?? "never"))
                    .foregroundStyle(.secondary)
                Text(appState.lastSyncSummary)
                    .foregroundStyle(.secondary)
                Spacer()
            }.padding().tabItem { Label("Summary", systemImage: "info.circle") }

            VStack(alignment: .leading) {
                Text("Recent warnings").font(.headline)
                List(appState.recentWarnings, id: \.self) { Text($0).font(.caption) }
            }.padding().tabItem { Label("Warnings", systemImage: "exclamationmark.triangle") }

            VStack(alignment: .leading) {
                Text("Recent errors").font(.headline)
                List(appState.recentErrors, id: \.self) { Text($0).font(.caption) }
            }.padding().tabItem { Label("Errors", systemImage: "xmark.octagon") }
        }
        .padding()
    }

    private var summaryText: String {
        switch appState.icon {
        case .idle:    return "Idle"
        case .syncing: return "Syncing…"
        case .success: return "Last sync succeeded"
        case .partial: return "Last sync had warnings"
        case .error:   return "Last sync failed"
        }
    }

    private func iconName(_ icon: AppState.SyncIcon) -> String {
        switch icon {
        case .idle: return "circle"
        case .syncing: return "arrow.triangle.2.circlepath"
        case .success: return "checkmark.circle.fill"
        case .partial: return "exclamationmark.triangle.fill"
        case .error: return "xmark.octagon.fill"
        }
    }
}
```

- [ ] **Step 2: Build + manual smoke test**

Open Status window. The three tabs should render, even if empty.

- [ ] **Step 3: Commit**

```bash
git add App/Sources/Status/StatusView.swift
git commit -m "feat(app): StatusView — summary + warnings + errors tabs"
```

---

## Task 8: LaunchAtLoginManager via SMAppService

**Files:**
- Create: `App/Sources/Sync/LaunchAtLoginManager.swift`
- Modify: `App/Sources/Settings/SettingsView.swift` (add a toggle)

- [ ] **Step 1: Implement `LaunchAtLoginManager.swift`**

```swift
import Foundation
import ServiceManagement

@MainActor
final class LaunchAtLoginManager {
    static let shared = LaunchAtLoginManager()

    var isEnabled: Bool {
        SMAppService.mainApp.status == .enabled
    }

    func setEnabled(_ enabled: Bool) throws {
        if enabled {
            try SMAppService.mainApp.register()
        } else {
            try SMAppService.mainApp.unregister()
        }
    }
}
```

- [ ] **Step 2: Add toggle in SettingsView**

In `SettingsView`, add a new section before the Save section:

```swift
Section("Startup") {
    Toggle("Launch remsync at login", isOn: Binding(
        get: { LaunchAtLoginManager.shared.isEnabled },
        set: { newValue in
            do { try LaunchAtLoginManager.shared.setEnabled(newValue) }
            catch { pingResult = "✗ \(error.localizedDescription)" }
        }
    ))
}
```

- [ ] **Step 3: Build + manual smoke test**

Toggle the setting on, restart your Mac, verify remsync starts. Then toggle off.

- [ ] **Step 4: Commit**

```bash
git add App/Sources/Sync/LaunchAtLoginManager.swift App/Sources/Settings/SettingsView.swift
git commit -m "feat(app): launch-at-login via SMAppService"
```

---

## Task 9: SyncRunner — periodic + EventKit notification

**Files:**
- Create: `App/Sources/Sync/SyncRunner.swift`
- Modify: `App/Sources/MenuBar/StatusBarController.swift`

- [ ] **Step 1: Implement `SyncRunner.swift`**

```swift
import Foundation
import EventKit
import Combine
import RemsyncCore

@MainActor
final class SyncRunner {
    private let container: AppContainer
    private let appState: AppState
    private var timerTask: Task<Void, Never>?
    private var notifObserver: NSObjectProtocol?
    private var pending = false
    private var running = false

    init(container: AppContainer, appState: AppState) {
        self.container = container
        self.appState = appState
    }

    func start() {
        let interval = container.config?.sync.intervalSeconds ?? 30
        timerTask = Task { [weak self] in
            while !Task.isCancelled {
                try? await Task.sleep(nanoseconds: UInt64(interval) * 1_000_000_000)
                await self?.kick()
            }
        }
        if container.config?.sync.enableEventKitNotifications ?? true {
            notifObserver = NotificationCenter.default.addObserver(
                forName: .EKEventStoreChanged, object: nil, queue: .main
            ) { [weak self] _ in
                Task { await self?.kick() }
            }
        }
    }

    func stop() {
        timerTask?.cancel(); timerTask = nil
        if let o = notifObserver { NotificationCenter.default.removeObserver(o) }
        notifObserver = nil
    }

    /// Public entry: run a pass now. Coalesces if one is already running.
    func kick() async {
        if running { pending = true; return }
        running = true
        defer {
            running = false
            if pending { pending = false; Task { await kick() } }
        }
        guard let fh = container.familyhubClient else {
            appState.recordError("FamilyHub not configured")
            return
        }
        appState.icon = .syncing
        do {
            let coordinator = SyncCoordinator(
                state: container.state, reminders: container.reminders, familyhub: fh)
            try await coordinator.runOnce()
            appState.recordSuccess(summary: "Sync completed")
        } catch let err as RemsyncError {
            appState.recordError(err.errorDescription ?? "unknown")
        } catch {
            appState.recordError(error.localizedDescription)
        }
    }
}
```

- [ ] **Step 2: Wire `SyncRunner` into `StatusBarController`**

Add a property:

```swift
private var syncRunner: SyncRunner?
```

In `applicationDidFinishLaunching`, after the onboarding gate:

```swift
syncRunner = SyncRunner(container: container, appState: appState)
syncRunner?.start()

// Update the icon as appState changes
appState.$icon.sink { [weak self] s in
    let mapped: StatusIconState = {
        switch s {
        case .idle: return .idle
        case .syncing: return .syncing
        case .success: return .success
        case .partial: return .partial
        case .error: return .error
        }
    }()
    self?.updateIcon(mapped)
}.store(in: &cancellables)
```

Add cancellable storage:

```swift
private var cancellables: Set<AnyCancellable> = []
```

Make `StatusBarController` import Combine.

Update `syncNow`:

```swift
@objc func syncNow() {
    Task { await syncRunner?.kick() }
}
```

- [ ] **Step 3: Build + manual smoke test**

Open the app. After 30 seconds, a sync pass should fire (icon flickers to syncing then success). Edit a reminder in Reminders.app; within ~1 second, sync should fire again from the EK notification.

- [ ] **Step 4: Commit**

```bash
git add App/Sources/Sync/SyncRunner.swift App/Sources/MenuBar/StatusBarController.swift
git commit -m "feat(app): SyncRunner — periodic timer + EKEventStoreChanged-driven kicks"
```

---

## Task 10: Onboarding flow

**Files:**
- Modify: `App/Sources/Onboarding/OnboardingView.swift`

- [ ] **Step 1: Implement multi-step onboarding**

```swift
import SwiftUI
import EventKit
import RemsyncCore

struct OnboardingView: View {
    @EnvironmentObject var container: AppContainer
    @EnvironmentObject var appState: AppState
    let onDone: () -> Void

    @State private var step = 0
    @State private var ekStatus: ReminderAuthorizationStatus?
    @State private var baseURL: String = ""
    @State private var token: String = ""
    @State private var pingResult: String?

    var body: some View {
        VStack(alignment: .leading, spacing: 16) {
            Text("Welcome to remsync").font(.title)
            switch step {
            case 0: permissionStep
            case 1: connectionStep
            case 2: finalStep
            default: EmptyView()
            }
            Spacer()
            HStack {
                if step > 0 {
                    Button("Back") { step -= 1 }
                }
                Spacer()
                if step < 2 {
                    Button(step == 0 ? "Continue" : "Save & continue", action: nextStep)
                        .disabled(!canAdvance)
                } else {
                    Button("Done") { onDone() }
                }
            }
        }.padding(24).frame(width: 540, height: 360)
    }

    private var permissionStep: some View {
        VStack(alignment: .leading, spacing: 12) {
            Text("1. Reminders permission").font(.headline)
            Text("remsync needs access to your Reminders. Click the button below to request it.")
            HStack {
                Button("Request access") { Task { await requestAccess() } }
                if let s = ekStatus {
                    Text(s == .authorized ? "✓ Granted" : "✗ \(s)")
                        .foregroundStyle(s == .authorized ? .green : .red)
                }
            }
        }
    }

    private var connectionStep: some View {
        VStack(alignment: .leading, spacing: 12) {
            Text("2. Connect to FamilyHub").font(.headline)
            TextField("Base URL", text: $baseURL,
                      prompt: Text("https://familyhub.example.lan"))
            SecureField("Bearer token (fh_…)", text: $token)
            HStack {
                Button("Test connection") { Task { await testConnection() } }
                if let p = pingResult {
                    Text(p).foregroundStyle(p.hasPrefix("✓") ? .green : .red)
                }
            }
        }
    }

    private var finalStep: some View {
        VStack(alignment: .leading, spacing: 12) {
            Text("3. You're set").font(.headline)
            Text("Next, open the Mappings window from the menu bar and map each Apple Reminders list to a FamilyHub list or grocery store.")
            Text("Then open Reconciliation if you have pre-existing items to review.")
        }
    }

    private var canAdvance: Bool {
        switch step {
        case 0: return ekStatus == .authorized
        case 1: return pingResult?.hasPrefix("✓") == true
        default: return true
        }
    }

    private func nextStep() {
        if step == 1 { saveConfig() }
        step += 1
    }

    private func requestAccess() async {
        ekStatus = try? await container.reminders.requestAccess()
    }

    private func testConnection() async {
        guard let url = URL(string: baseURL), !token.isEmpty else {
            pingResult = "✗ enter URL and token"; return
        }
        let client = FamilyHubHTTPClient(baseURL: url, tokenProvider: { token })
        do {
            let lists = try await client.lists.list()
            pingResult = "✓ \(lists.count) lists"
        } catch {
            pingResult = "✗ \(error.localizedDescription)"
        }
    }

    private func saveConfig() {
        guard let url = URL(string: baseURL) else { return }
        let cfg = Config(
            familyhub: .init(baseURL: url, bearerTokenKeychainID: "remsync.familyhub.token"),
            sync: .init(intervalSeconds: 30, enableEventKitNotifications: true),
            logging: .init(level: .info, file: "~/Library/Logs/remsync/remsync.log"))
        try? container.saveConfig(cfg)
        try? container.saveToken(token)
    }
}
```

- [ ] **Step 2: Build + manual smoke test**

Delete `~/Library/Application Support/remsync/config.yaml` and the Keychain entry to simulate first launch. Launch the app. Onboarding window opens automatically. Walk through the three steps. After "Done", the menu bar should be active and the app should start syncing.

- [ ] **Step 3: Commit**

```bash
git add App/Sources/Onboarding/OnboardingView.swift
git commit -m "feat(app): 3-step onboarding (permission, FH connect, finish)"
```

---

## Task 11: CLI remains functional as debug tool

**Files:**
- Modify: `Sources/remsync-cli/main.swift` (if needed)

The CLI built in Phases 1–3 is still useful for debugging (no GUI side-effects). Verify it still builds.

- [ ] **Step 1: Build the CLI**

Run: `swift build`
Expected: `.build/debug/remsync` exists and `remsync help` works.

- [ ] **Step 2: Run a smoke test**

Run: `.build/debug/remsync ping`
Expected: Connects to FH using the same Keychain entry the app uses.

- [ ] **Step 3: Commit (if changes were needed)**

```bash
git diff --stat        # if anything changed
git add -p
git commit -m "fix(cli): keep CLI compatible after Phase 5 changes"
```

If no changes were required, skip the commit.

---

## Task 12: Smoke-test runbook for the app

**Files:**
- Create: `docs/superpowers/plans/phase-5-app-runbook.md`

- [ ] **Step 1: Write the runbook**

```markdown
# Phase 5 App Smoke Test Runbook

After implementing Phase 5, build and run the menu bar app end-to-end.

## Build

    xcodegen generate
    xcodebuild -project remsync-app.xcodeproj -scheme remsync-app -configuration Debug -derivedDataPath build
    open build/Build/Products/Debug/remsync-app.app

## Onboarding

1. First launch shows the onboarding window.
2. Click "Request access" — the macOS Reminders permission prompt appears.
   Grant access. Status should show "✓ Granted".
3. Continue. Enter your FH URL and bearer token. Click "Test connection".
   Should report a list count.
4. Save & continue → Done. The window closes.

## Menu bar

1. The menu bar should show an icon (idle, then briefly syncing, then success).
2. Click the icon — menu shows Sync now / Mappings / Reconcile / Status / Settings / Quit.

## Mappings

1. Open Mappings. All Apple reminder lists appear with kind = Skip and target = —.
2. Pick "Tasks" for one list and choose an FH list as target.
3. Pick "Grocery" for another list and choose a store (or Any Store).
4. Close and reopen the window. Values persist.

## Reconciliation

1. Open Reconciliation. Pick a mapped list with prior content.
2. Verify the side-by-side rows. Try setting actions and clicking Apply.
3. Apple → FH on an Apple-only row should NOT delete the Apple side.
4. Apple → FH on a row with both should delete the FH side. (Verify in FH.)

## Sync

1. Add a reminder in Reminders.app to a mapped list.
2. Within ~1 second (EK notification) the status icon should flash to syncing.
3. Confirm the task appeared in FH.
4. Edit the task in FH.
5. Within 30 seconds (timer) sync runs again; the Apple side updates.

## Launch at login

1. Open Settings. Toggle "Launch remsync at login" on.
2. Log out / restart. remsync starts automatically.
3. Toggle off and verify it doesn't start.

## Status

1. Status window shows last sync time + summary.
2. Force an error (e.g., disable network) and run Sync Now.
3. Status icon goes red. Errors tab lists the failure.

## TCC trap (one-time, expected)

The first sync from the app after install asks for Reminders permission again
if it wasn't granted via onboarding — that's expected because TCC keys on
bundle identifier. Once granted, subsequent runs are silent.
```

- [ ] **Step 2: Commit**

```bash
git add docs/superpowers/plans/phase-5-app-runbook.md
git commit -m "docs: Phase 5 menu bar app smoke test runbook"
```

---

## Done — what you have after Phase 5

A complete, native macOS menu bar app:

- Onboarding wizard (TCC grant + FH URL/token + intro)
- Menu bar icon with five states (idle / syncing / success / partial / error)
- SettingsView (URL, token, sync interval, EK notifications toggle, launch-at-login)
- MappingView (Apple ↔ FH list/store mappings)
- ReconciliationView (side-by-side per-mapping initial reconciliation)
- StatusView (summary + warnings + errors tabs)
- Periodic sync (configurable interval) + EKEventStoreChangedNotification near-real-time pickup
- Launch-at-login via SMAppService
- CLI remains available as a debug tool

## Risks / known limitations

- The reconciliation wizard's "Link" action is a placeholder — it doesn't currently create the explicit mapping rows. The next sync pass will see "both exist, no mapping" and log a warning; user has to delete one side first. A v1.1 improvement: implement explicit mapping-row creation on "Link" with the user's choice of which side's metadata wins for the initial snapshot hashes.
- TCC permission is per-bundle. If you ever rename the bundle identifier in `project.yml`, you'll have to re-grant Reminders access.
- Without code signing + notarization, Gatekeeper will warn the first time you open the .app. Right-click → Open to allow it once; subsequent launches are silent.
- `xcodegen` regenerates `project.pbxproj` from `project.yml`. Any settings tweaks made in Xcode's GUI will be overwritten on the next `xcodegen generate`. Keep settings in `project.yml`.
- The unsigned app cannot ship to the Mac App Store and cannot be distributed publicly without Developer ID + notarization. For personal use on your own Mac Mini, this is fine.

## Where to from here

remsync is feature-complete relative to the design spec. Future enhancements (not planned):

- Calendar event sync (separate scope)
- Webhook receiver for FH push notifications (would replace 30s polling)
- Multiple FH instances (one process, multiple sources)
- Apple Reminders list creation from remsync (rather than requiring lists to pre-exist)
- Tag entity deletion propagation
- iOS/iPadOS companion app (would need a separate EventKit target)
