# Extension Ideas: Veyrn
Date: 2026-08-24
Context: Veyrn is a native SwiftUI Vikunja client for macOS, iOS, watchOS, widgets, offline edits, reminders, and multi-account use.

## Homelab integration surface

The homelab already has Traefik v3 behind Cloudflare Tunnel, a full Prometheus/Grafana/Loki/Alertmanager/Tempo/OTEL monitoring stack, Home Assistant, Mattermost, Hermes with Ollama, and Jellyfin with Jellystat. That gives Veyrn a real surface for authenticated task capture, event notifications, local AI assistance, and operational visibility. The local memory record also documents dual-write Backblaze B2 and AWS S3 backups, which matters if Veyrn gains a companion service or task-history store.

## Quick wins

### Show queued edits in the interface
- **Effort:** S (<1 hr) · **Impact:** med
- **Anchor:** `VikunjaWidgetApp/TaskStore.swift:37-43,608-898` and `VikunjaCore/Outbox.swift:42-105` - the outbox is observable and drain failures are already tracked, but the normal list UI has no obvious queue count or retry affordance.
- **Why:** A small offline-status row with "3 edits queued" and "Retry" would make the existing offline behavior legible and reduce uncertainty after a failed sync.

### Make Quick Add explain ambiguous tokens
- **Effort:** S (<1 hr) · **Impact:** med
- **Anchor:** `VikunjaWidgetApp/QuickAddSheet.swift:43-57,108-122` and `VikunjaCore/QuickAddParser.swift:26-38,206-245` - parsing is live and preview chips are already present, but unknown labels/projects are silently treated as raw names.
- **Why:** A lightweight "new label" or "project not found" hint would make the parser safer without changing its compact capture flow.

## New features

### Search all cached tasks, projects, and labels
- **Effort:** M (half-day) · **Impact:** high
- **Anchor:** `VikunjaWidgetApp/TaskStore.swift:363-421` - search is currently scoped to the logbook path, while the main store already holds undone tasks, completed tasks, projects, and labels.
- **Why:** A unified local search would make the app useful as a recall tool instead of forcing users to navigate project lists or wait for a server query.

### Multi-select batch actions
- **Effort:** M (half-day) · **Impact:** high
- **Anchor:** `VikunjaWidgetApp/TaskListToolbar.swift:1-110` and `VikunjaWidgetApp/TaskStore.swift:436-583` - list-level toolbar actions exist and the store already has create, update, complete, reopen, and undo paths.
- **Why:** Selection-based complete, move, label, priority, and due-date actions would turn recurring cleanup from one-task-at-a-time work into a fast batch operation while reusing the existing mutation and outbox paths.

### Project templates and reusable task packs
- **Effort:** L (multi-day) · **Impact:** high
- **Anchor:** `VikunjaCore/BulkImportParser.swift`, `VikunjaWidgetApp/BulkImportSheet.swift`, and `VikunjaCore/VikunjaAPI.swift:383-419` - bulk import already creates many tasks in one operation, and Quick Add already supports subtasks and recurrence.
- **Why:** Saving a parsed bulk list as a named template would support routines such as weekly review, travel preparation, and recurring household checklists without introducing a second task model.

### Deep links to a task and project from every action surface
- **Effort:** M (half-day) · **Impact:** high
- **Anchor:** `VikunjaWidgetApp/ShortcutRouter.swift:8-19`, `VikunjaWidgetApp/NotificationResponseHandler.swift:5-115`, and `VikunjaWidgetExtension/CompleteTaskIntent.swift:7-57` - shortcuts, notifications, and widget intents already identify tasks but do not form one consistent navigation route.
- **Why:** A single `veyrn://task/<id>` and `veyrn://project/<id>` router would let notifications, widgets, Watch actions, Shortcuts, and share sheets open the same detail view reliably.

## New Docker services

### ntfy alert bridge for sync failures
- **Effort:** M (half-day) · **Impact:** med
- **Anchor:** `VikunjaWidgetApp/TaskStore.swift:184-216,608-898` and `VikunjaCore/DiagnosticLog.swift:16-22` - the app can distinguish transient refresh failures from actionable drain failures, but those signals only stay on-device.
- **Why:** A small ntfy container, routed through the existing Traefik and Cloudflare Tunnel surface, could receive only high-value events such as a stuck outbox, invalid token, or repeated server failure without turning every poll into a notification.

### Veyrn companion relay for webhooks and integrations
- **Effort:** L (multi-day) · **Impact:** high
- **Anchor:** `VikunjaCore/VikunjaAPI.swift:850-1015` and `VikunjaWidgetApp/ChangeBeacon.swift:1-18,190-230` - all API traffic has one transport chokepoint, while cross-device nudges deliberately cover only Veyrn devices and external edits still rely on polling.
- **Why:** A narrowly scoped relay service could accept Vikunja events or scheduled polls, normalize them, and fan out authenticated notifications to Veyrn, Mattermost, and Home Assistant without putting server tokens into each integration.

### Veyrn task gateway for local automation
- **Effort:** L (multi-day) · **Impact:** high
- **Anchor:** `VikunjaWidgetApp/QuickAddSheet.swift:648-744` and `VikunjaCore/VikunjaAPI.swift:267-339,471-515` - the app already contains the rules for creating tasks, labels, relations, and updates, but those capabilities are unavailable to non-Apple clients.
- **Why:** A small homelab service exposing a constrained, audited task-capture API would give Mattermost, Home Assistant, and local scripts one integration target while keeping Vikunja credentials server-side.

## Integrations

### Mattermost task capture and due-task digests
- **Effort:** M (half-day) · **Impact:** high
- **Anchor:** `VikunjaWidgetApp/QuickAddSheet.swift:108-122,648-744` plus `reference_homelab_architecture.md:8-30` - Mattermost is a real homelab service, and Veyrn already has a compact natural-language capture grammar.
- **Why:** A Mattermost bot can turn a message or reaction into the same Quick Add payload and post a morning digest of due tasks back into a private channel, using Traefik and Cloudflare Tunnel for the relay boundary.

### Home Assistant task announcements and capture
- **Effort:** M (half-day) · **Impact:** med
- **Anchor:** `VikunjaWidgetApp/ReminderScheduler.swift:56-101,104-131` plus `reference_homelab_architecture.md:24-30` - local reminder scheduling is already diff-based, and Home Assistant with Mosquitto is an existing stack.
- **Why:** Home Assistant could announce overdue or upcoming tasks on household devices and publish a simple MQTT or voice-capture event into the task gateway, with Mattermost as the fallback text channel.

### Hermes/Ollama planning assistant over Veyrn data
- **Effort:** L (multi-day) · **Impact:** high
- **Anchor:** `VikunjaCore/QuickAddParser.swift:17-38` and `reference_homelab_architecture.md:26-29` - the parser handles fixed tokens today, while the homelab already runs Hermes, Ollama, and Chroma.
- **Why:** A local-only assistant could turn requests such as "plan my afternoon" into a proposed set of task updates, then hand the user an explicit review step before anything reaches Vikunja.

### Jellyfin watchlist to task workflow
- **Effort:** M (half-day) · **Impact:** low
- **Anchor:** `VikunjaCore/VikunjaAPI.swift:267-339` and `reference_homelab_architecture.md:24-25` - Veyrn can create tasks with projects, labels, notes, reminders, and recurrence, while Jellyfin and Jellystat already provide a media activity surface.
- **Why:** A small integration could turn saved media or an unfinished series into labeled personal tasks such as "watch before trip" or "review season 2," giving the existing media stack a useful planning edge.

## Architectural improvements

### Split the API client by endpoint family
- **Effort:** L (multi-day) · **Impact:** high
- **Anchor:** `VikunjaCore/VikunjaAPI.swift:1-1081` - one file owns projects, tasks, labels, relations, API v1/v2 routing, retries, pagination, request batching, and the transport chokepoint.
- **Why:** Separating transport, capability detection, reads, and mutations would make changes safer and let new integrations reuse a stable client surface without adding more branches to the 1,081-line file.

### Introduce one shared sync coordinator
- **Effort:** L (multi-day) · **Impact:** high
- **Anchor:** `VikunjaWidgetApp/TaskStore.swift:122-218`, `VikunjaWidgetApp/BackgroundRefresh.swift:1-67`, and `VikunjaWidgetWatch/WatchStore.swift:20-41` - app foreground refresh, iOS background refresh, and Watch refresh each orchestrate overlapping fetch, cache, reminder, and timeline work.
- **Why:** A shared coordinator with explicit states such as cached, fetching, merged, queued, and failed would reduce drift between platforms and give widgets, Watch, and the main app one observable sync status.

### Inject time and calendar dependencies
- **Effort:** M (half-day) · **Impact:** med
- **Anchor:** `VikunjaCore/QuickAddParser.swift:91-145`, `VikunjaWidgetExtension/VikunjaTimelineProvider.swift:40-41,178-199`, and `VikunjaWidgetApp/ReminderScheduler.swift:65-73` - production code reads `Date()` and `Calendar.current` directly in parsing, grouping, and scheduling.
- **Why:** A clock/calendar abstraction would make timezone, midnight, daylight-saving, recurrence, and widget rollover behavior reproducible instead of requiring live-device testing.

### Generate entitlements from one source of truth
- **Effort:** M (half-day) · **Impact:** high
- **Anchor:** `Makefile:1-150` and `project.yml:1-220` - six entitlements repeat the App Group, Keychain access group, CloudKit, and push settings, while `make gen` rewrites them as generated output.
- **Why:** Moving identifiers and shared entitlement fields into one checked configuration would make forks and release changes less error-prone than editing repeated shell literals.

### Add structured sync performance counters
- **Effort:** M (half-day) · **Impact:** med
- **Anchor:** `VikunjaCore/DiagnosticLog.swift:78-130,317-330`, `VikunjaCore/VikunjaAPI.swift:128-165,850-1015`, and `VikunjaWidgetApp/TaskStore.swift:220-231` - timing and request-batch data already exist, but the important refresh phases are only encoded in free-form log text.
- **Why:** Recording bounded counters for v2 usage, v1 fallback, project fan-out size, outbox drain latency, stale-cache age, and widget timeout rate would make the next reliability pass much faster while preserving the existing redaction model.

## Wild ideas / spin-offs

### Veyrn compatibility lab for Vikunja releases
- **Effort:** L (multi-day) · **Impact:** high
- **Anchor:** `README.md:137-165` and `VikunjaCore/VikunjaAPI.swift:702-817` - the app supports API v1/v2 differences and documents behavior that changes across Vikunja versions, but there is no checked compatibility matrix.
- **Why:** A separate Docker-based harness could run representative reads and mutations against pinned Vikunja versions, catching fallback regressions before a release reaches TestFlight.

### A Shortcuts and CLI capture kit
- **Effort:** M (half-day) · **Impact:** med
- **Anchor:** `VikunjaWidgetApp/ShortcutRouter.swift:8-19`, `VikunjaWidgetApp/QuickAddSheet.swift:648-744`, and `VikunjaCore/VikunjaAPI.swift:267-339` - the app already has global hotkey, iOS Quick Actions, and a reusable create-task path.
- **Why:** A documented Shortcuts action plus a tiny macOS CLI could make Veyrn the same capture endpoint from shell scripts, Raycast-like launchers, and automation without requiring a full second client.

### Personal task-history analytics
- **Effort:** L (multi-day) · **Impact:** med
- **Anchor:** `VikunjaWidgetApp/TaskStore.swift:363-421`, `VikunjaWidgetApp/SettingsView.swift:70-74`, and `VikunjaCore/VikunjaAPI.swift:167-194` - completed-task history, opt-out analytics, and paged logbook fetches are already present.
- **Why:** An opt-in local report could show completion latency, overdue carryover, recurring-task load, and project balance without exporting task content to a third party.

