# Selection History for Revit - Implementation Plan

**Goal:** Build a Revit add-in that records recent selection sets in a modeless panel so users can instantly restore prior selections after click-off, view switches, or command execution. Performance-first design: large selections are never auto-captured, keeping Revit responsive.

**PRD:** See `C:\Code\VS\_workspace\temp\selection_history_prd.md` for full specification.
**TechBrief:** See `C:\Code\VS\_workspace\prds\SelectionHistory\TechBrief.md` for API research and technical decisions.

**Shared Library Integration:** Uses Pixeltools.Shared components (ExternalApplication, ActionEventHandler, RibbonExtensions, BamlHelper, DebounceTimer). Same integration pattern as ClipSelect/PBR/POC.

**GitHub Account:** `pixeltools-us` — use `push.ps1` for all pushes. Run `gh auth switch -u pixeltools-us` at session start.

---

## Key Technical Decisions (from TechBrief)

| Decision | Choice | Rationale |
|----------|--------|-----------|
| UI approach | Modeless WPF Window | Simpler than dockable panel, testable via AddInManager, promotable to dockable in v2 |
| Selection reading | ActionEventHandler.Raise() | Cannot read selection inside SelectionChanged handler; must re-enter valid API context |
| Storage (MVP) | In-memory only | No file I/O at runtime; persistence is v2 |
| Target Revit | 2023, 2024, 2025, 2026 | SelectionChanged event available on all (introduced in R2023) |
| Framework | net48 (R23/R24) + net8.0-windows (R25/R26) | Same multi-target pattern as PBR/POC |
| Debounce | 300ms default (configurable 200-600ms) | Suppress rapid successive SelectionChanged events |
| Large threshold | 2,000 elements default | Above this, create SkippedLarge entry (count only, no IDs) |
| History cap | 50 entries default (configurable 10-200) | Bounded memory; oldest non-pinned evicted first |

---

## Pixeltools.Shared Components to Use

| Component | Location | Use Case in SelectionHistory |
|-----------|----------|------------------------------|
| **ExternalApplication** | `Revit/` | Base class for App.cs; subscribe to SelectionChanged in OnStartup() |
| **ActionEventHandler** | `Revit/` | Re-enter valid API context from SelectionChanged handler to read selection |
| **ExternalCommand** | `Revit/` | Base class for ribbon commands (toggle window, restore selection) |
| **RibbonExtensions** | `Revit/` | Ribbon tab/button setup |
| **BamlHelper** | `Revit/` | BAML fix for AddInManager dev testing |
| **DebounceTimer** | `Filtering/` | Debounce rapid SelectionChanged events (300ms default) |
| **AboutDialogBase** | `UI/Dialogs/` | About dialog with version, website, language selector |
| **LocalizationHelper** | `Localization/` | SetCultureFromRevit() at startup |

### Components NOT Used (and why)

| Component | Reason |
|-----------|--------|
| SettingsManager | Not needed for MVP (in-memory only). Available for v2 persistence. |
| UndoManager | SelectionHistory is a linear log, not an undo/redo stack. Simple LinkedList with cap. |
| FilterCompiler | No text filtering/matching needed |
| NaturalSortComparer | History list sorted by time, not name |
| DragDropBehavior | No drag-drop reorder needed |
| ColumnStateManager | Simple list, no column persistence |
| MultiSelectPickerDialog | No multi-select picker needed |
| EntitlementService | Free plugin (for now) |

---

## Project Structure

```
Selection-History-for-Revit/
├── SelectionHistory.sln
├── CLAUDE.md                              # Project-specific context
├── PLAN.md                                # This file
├── DEVLOG.md                              # Public devlog (auto-appended at milestones)
├── .gitignore                             # Standard Pixeltools gitignore
├── SelectionHistory/
│   ├── SelectionHistory.csproj            # Multi-target: net48 (R23/R24), net8.0-windows (R25/R26)
│   ├── SelectionHistory.addin             # Revit add-in manifest
│   ├── Properties/
│   │   └── AssemblyInfo.cs                # Version, GUID, metadata
│   ├── App.cs                             # ExternalApplication: subscribe SelectionChanged, register ribbon
│   ├── Commands/
│   │   ├── ToggleWindowCommand.cs         # IExternalCommand: show/hide history window
│   │   └── RestoreLastCommand.cs          # IExternalCommand: restore most recent captured entry (keyboard shortcut)
│   ├── Core/
│   │   ├── SelectionEntry.cs              # Data model: timestamp, count, ElementIds, type, pin, label
│   │   ├── EntryType.cs                   # Enum: CapturedIds, SkippedLarge
│   │   ├── SelectionHistoryService.cs     # In-memory history: add, evict, pin, clear, per-document
│   │   ├── SelectionCaptureHandler.cs     # SelectionChanged event → debounce → ActionEventHandler → capture
│   │   └── SelectionRestorer.cs           # Restore selection via ExternalEvent, with suppression flag
│   ├── UI/
│   │   ├── SelectionHistoryWindow.xaml    # Modeless WPF window: entry list, controls, settings
│   │   ├── SelectionHistoryWindow.xaml.cs # Code-behind: data binding, button handlers
│   │   ├── Converters/
│   │   │   ├── TimestampToRelativeConverter.cs   # "15s ago", "2m ago" display
│   │   │   ├── EntryTypeToStatusConverter.cs     # Badge text: "Captured" / "Skipped (Large)"
│   │   │   └── BoolToVisibilityConverter.cs      # Pin icon, action button visibility
│   │   └── SettingsPanel.xaml             # Inline settings (thresholds, caps, policies) — or section within main window
│   └── Resources/
│       ├── Styles.xaml                    # Dark theme styles (consistent with ClipSelect)
│       ├── Strings.resx                   # English localization strings
│       ├── Strings.Designer.cs            # Strongly-typed resource class
│       ├── icon16.png                     # Ribbon icon 16x16
│       └── icon32.png                     # Ribbon icon 32x32
```

---

## Phases

### Phase 1: Project Setup & Solution Shell
**Estimated: 1 session**

- [ ] Create `Selection-History-for-Revit/` directory and `SelectionHistory.sln`
- [ ] Create `SelectionHistory.csproj` with multi-target framework (net48 for R23/R24, net8.0-windows for R25/R26)
  - [ ] Build configurations: Debug.R23, Debug.R24, Debug.R25, Debug.R26, Release.R23, Release.R24, Release.R25, Release.R26
  - [ ] REVIT20XX_OR_GREATER define constants (manual, same as PBR/POC)
  - [ ] RevitAPI/RevitAPIUI direct file refs (compile-only, `Private="false"`)
  - [ ] Transitive dependency pins for net48 (System.Buffers, System.Memory, etc.)
- [ ] Add `<ProjectReference>` to `Pixeltools.Shared`
- [ ] Add JetBrains.Annotations (compile-only: `PrivateAssets="All" ExcludeAssets="runtime"`)
- [ ] Create `Properties/AssemblyInfo.cs` with version 1.0.0.0 and real GUID
- [ ] Create `SelectionHistory.addin` manifest with correct assembly name and class path
- [ ] Create `App.cs` (ExternalApplication subclass)
  - [ ] Register ribbon tab/button using RibbonExtensions
  - [ ] Placeholder icons (borrow from existing project, replace later)
  - [ ] LocalizationHelper.SetCultureFromRevit() at startup
- [ ] Create `ToggleWindowCommand.cs` (IExternalCommand — show/hide placeholder window)
- [ ] Create placeholder `SelectionHistoryWindow.xaml` (dark theme shell, empty list)
- [ ] Create `.gitignore` from Pixeltools template (include CLAUDE.md, push.ps1)
- [ ] Create `CLAUDE.md` for SelectionHistory project
- [ ] Initialize git repo and create remote on GitHub (`pixeltools-us` account)
- [ ] Verify build: Debug.R24 (net48) builds clean — 0 errors, 0 warnings
- [ ] Verify build: Debug.R26 (net8.0-windows) builds clean

**Shared Library Validation:**
- [ ] `<ProjectReference>` to Pixeltools.Shared resolves correctly
- [ ] ExternalApplication base class works (OnStartup/OnShutdown)
- [ ] RibbonExtensions creates tab and button
- [ ] WindowExtensions.ShowAsOwnedDialog works for modeless window

**Notes:**
- Follow same csproj structure as PBR/POC (proven pattern)
- No Nice3point packages — fully removed across all active projects
- Icon assets are placeholder — design proper icons before App Store submission

---

### Phase 2: Core Service Layer (No UI)
**Estimated: 1 session**

Build the in-memory history service and data model. Pure logic, testable without Revit where possible.

**Data Model:**
- [ ] Create `EntryType.cs` enum: `CapturedIds`, `SkippedLarge`
- [ ] Create `SelectionEntry.cs` record/class:
  - [ ] `EntryId` (GUID)
  - [ ] `DocKey` (runtime document identity — string hash or pointer-based key)
  - [ ] `CreatedAtUtc` (DateTime)
  - [ ] `SelectionCount` (int)
  - [ ] `EntryType` (enum)
  - [ ] `ElementIds` (IReadOnlyList<ElementId> — null for SkippedLarge)
  - [ ] `IsPinned` (bool)
  - [ ] `UserLabel` (string, optional)
  - [ ] `Warnings` (List<string> — e.g., "5 elements missing on restore")

**SelectionHistoryService:**
- [ ] Per-document history store: `Dictionary<string, List<SelectionEntry>>`
- [ ] `AddEntry(docKey, entry)` — append to document's history list
- [ ] Eviction policy: remove oldest non-pinned when cap exceeded (default 50)
- [ ] Pinned entry cap (default 20) — evict oldest pinned if exceeded
- [ ] `GetHistory(docKey)` — return entries for current document
- [ ] `ClearHistory(docKey)` — remove all non-pinned entries
- [ ] `PinEntry(entryId)` / `UnpinEntry(entryId)`
- [ ] `RenameEntry(entryId, label)` — set user label
- [ ] `RemoveDocument(docKey)` — clean up on document close
- [ ] `GetMostRecentCaptured(docKey)` — for "restore last" shortcut
- [ ] Thread-safety: lock around mutations (SelectionChanged fires on Revit main thread, but defensive)

**Duplicate Detection:**
- [ ] Consecutive identical selection check (same ElementId set) — skip duplicate entry
- [ ] Comparison method: count + sorted ID hash (O(n log n) for small/medium, skipped for large)

**Settings Model (in-memory for MVP):**
- [ ] `SelectionHistorySettings` class:
  - [ ] `SmallThreshold` (default 300)
  - [ ] `LargeThreshold` (default 2,000)
  - [ ] `HardCeiling` (default 25,000 — force skip regardless of policy)
  - [ ] `HistoryCap` (default 50, range 10-200)
  - [ ] `PinnedCap` (default 20)
  - [ ] `DebounceMs` (default 300, range 200-600)
  - [ ] `LargePolicy` enum: Skip, CaptureTruncated, OnDemandOnly (default: Skip)

**Unit Tests:**
- [ ] Create `SelectionHistory.Tests` project (net8.0, xUnit)
- [ ] SelectionHistoryService: add/evict/pin/unpin/clear/rename tests
- [ ] Eviction order: oldest non-pinned removed first
- [ ] Pinned cap enforcement
- [ ] Duplicate detection: consecutive identical selections skipped
- [ ] Settings validation: range clamping for thresholds and caps
- [ ] Per-document isolation: entries for doc A don't appear in doc B

**Notes:**
- ElementId storage: 8 bytes each on net48 (stored as long). 50 entries x 2,000 IDs = 800 KB max. Trivial memory.
- DocKey strategy: use `Document.GetHashCode()` or `Document.PathName` hash — needs to be stable within a session but not across sessions.
- No serialization needed for MVP — everything lives in memory and dies with Revit session.

---

### Phase 3: Selection Capture Pipeline
**Estimated: 1 session**

Wire the SelectionChanged event through debounce to the history service. This is the critical performance path.

**SelectionCaptureHandler:**
- [ ] Subscribe to `UIControlledApplication.SelectionChanged` in `App.OnStartup()`
- [ ] Inside handler: read selection count from `SelectionChangedEventArgs`
  - [ ] If count == 0, skip (deselection — optionally record, but default skip)
  - [ ] If count > 0, start/reset debounce timer
- [ ] **O(1) handler requirement:** handler must NOT enumerate IDs, call GetElement, or do UI work
- [ ] Store pending state: `_pendingCount`, `_pendingDocKey`, `_pendingTimestamp`

**Debounce Integration:**
- [ ] Use `DebounceTimer` from Pixeltools.Shared (300ms default)
- [ ] On debounce fire: raise `ActionEventHandler` to enter valid API context
- [ ] Inside ActionEventHandler.Execute():
  - [ ] Call `uidoc.Selection.GetElementIds()` to get actual IDs
  - [ ] Apply tiered capture policy:
    - [ ] Count <= SmallThreshold (300): auto-capture IDs → CapturedIds entry
    - [ ] Count 301-LargeThreshold (2,000): auto-capture IDs → CapturedIds entry (no metadata)
    - [ ] Count > LargeThreshold: create SkippedLarge entry (count only, no IDs)
    - [ ] Count > HardCeiling (25,000): force SkippedLarge regardless of policy
  - [ ] Check for consecutive duplicate (skip if same as last entry)
  - [ ] Add entry to SelectionHistoryService
  - [ ] Notify UI to refresh (PropertyChanged or event)

**Suppression Flag:**
- [ ] `_isSuppressed` flag on SelectionCaptureHandler
- [ ] Set true before programmatic selection restore, false after
- [ ] Prevents restore action from creating a new history entry
- [ ] Must be reset even if restore throws (try/finally)

**Testing Strategy:**
- [ ] Manual test in Revit via AddInManager:
  - [ ] Select 1 element → entry appears after debounce
  - [ ] Select 5 elements → entry appears with count 5
  - [ ] Click off (deselect) → no entry (or empty entry, per design)
  - [ ] Rapid click-click-click → only final settled selection captured
  - [ ] Box-select 100 elements → single CapturedIds entry
  - [ ] Verify handler timing: should be <10ms typical

**Notes:**
- CRITICAL: SelectionChanged handler cannot call `uidoc.Selection.GetElementIds()` directly. Must use ActionEventHandler.Raise() pattern.
- DebounceTimer callback fires on the thread that created it — ensure it's on the Revit main thread or marshal correctly.
- The suppression flag is essential to prevent infinite loops (restore triggers SelectionChanged which would create a new entry).

---

### Phase 4: Selection Restore
**Estimated: 0.5-1 session**

Implement the restore flow — clicking a history entry re-selects those elements in Revit.

**SelectionRestorer:**
- [ ] `Restore(SelectionEntry entry)` method
- [ ] Set suppression flag on capture handler before restoring
- [ ] Call `UIDocument.Selection.SetElementIds(entry.ElementIds)` via ActionEventHandler
- [ ] Validate IDs before restore: filter to elements that still exist in the document
- [ ] If some elements missing: restore valid subset, add warning to entry ("X of Y elements missing")
- [ ] If all elements missing: show notification, do not attempt restore
- [ ] Clear suppression flag in finally block

**RestoreLastCommand:**
- [ ] IExternalCommand for keyboard shortcut binding
- [ ] Get most recent CapturedIds entry from service
- [ ] Trigger restore via SelectionRestorer
- [ ] If no captured entries exist, show "No selection history" notification

**Error Handling:**
- [ ] Wrap SetElementIds in try/catch (Revit can throw if document state changed)
- [ ] Handle `InvalidOperationException` (both System and Autodesk.Revit.Exceptions variants)
- [ ] Show TaskDialog on unrecoverable error, never crash Revit

**Testing:**
- [ ] Manual test: select elements → click off → click history entry → elements re-selected
- [ ] Manual test: delete an element → restore entry containing it → remaining elements selected + warning
- [ ] Manual test: restore does NOT create a duplicate history entry (suppression working)
- [ ] Manual test: RestoreLastCommand via keyboard shortcut

---

### Phase 5: WPF Window & Data Binding
**Estimated: 1-2 sessions**

Build the full modeless window UI with data binding to the history service.

**SelectionHistoryWindow.xaml:**
- [ ] Dark theme (Background="#1E1E1E", Foreground="#D4D4D4" — consistent with ClipSelect)
- [ ] Header bar: "Selection History" title + document name indicator
- [ ] Entry list (ItemsControl or ListBox with DataTemplate):
  - [ ] Relative timestamp ("15s ago", "2m ago") — live-updating via timer
  - [ ] Element count ("{N} items")
  - [ ] Status badge: "Captured" (green) / "Skipped (Large)" (yellow) / "Pinned" (blue flag)
  - [ ] Pin/Unpin toggle button per entry
  - [ ] User label (if set) displayed above/below count
- [ ] Virtualized list (VirtualizingStackPanel) — no rendering proportional to selection size
- [ ] SkippedLarge entry actions:
  - [ ] "Snapshot anyway..." button → confirm dialog → capture IDs on demand
  - [ ] "Save as Selection Set..." button → delegate to Revit built-in command
- [ ] Control bar:
  - [ ] Clear button (removes non-pinned entries, confirmation if >5 entries)
  - [ ] Settings gear icon → expand/collapse inline settings panel
  - [ ] About "?" button → AboutDialogBase

**Converters:**
- [ ] `TimestampToRelativeConverter` — DateTime → "Xs ago" / "Xm ago" / "Xh ago"
- [ ] `EntryTypeToStatusConverter` — EntryType + IsPinned → badge text and color
- [ ] `BoolToVisibilityConverter` — standard WPF converter

**Settings Panel (inline or expandable section):**
- [ ] Debounce time slider (200-600ms)
- [ ] Large threshold input (default 2,000)
- [ ] History cap input (default 50, range 10-200)
- [ ] Large policy dropdown: Skip / Capture Truncated / On-Demand Only
- [ ] Hard ceiling display (25,000 — informational, not user-editable)
- [ ] Reset to Defaults button

**Window Lifecycle:**
- [ ] Toggle command: if window null/closed → create and show; if open → bring to front
- [ ] On document switch: refresh list to show current document's history
- [ ] On document close: clear that document's history, refresh if it was active
- [ ] BamlHelper.LoadBaml pattern for AddInManager testing compatibility
- [ ] Window position not persisted (MVP) — always opens at default position

**Timestamp Refresh Timer:**
- [ ] DispatcherTimer (every 10 seconds) updates relative timestamps
- [ ] Timer starts when window opens, stops when window closes
- [ ] Lightweight: only updates display strings, no recalculation of history

**Localization:**
- [ ] Create `Strings.resx` with all user-facing strings
- [ ] Create `Strings.Designer.cs` (hand-written strongly-typed resource class)
- [ ] XAML bindings via `{x:Static res:Strings.KeyName}`
- [ ] Code-behind strings via `Strings.KeyName`

**Build & Test:**
- [ ] R24 (net48) builds clean
- [ ] R26 (net8.0-windows) builds clean
- [ ] Manual test: window opens, entries appear, clicking restores selection
- [ ] Manual test: pin/unpin works, clear removes non-pinned only
- [ ] Manual test: settings changes take effect immediately

**Notes:**
- Modeless window needs `Show()` not `ShowDialog()` — user continues working in Revit while panel is visible
- Must handle Revit main thread requirement: all UI updates through Dispatcher if triggered from events
- "Save as Selection Set" delegates to Revit's built-in `PostableCommand.EditSelection` — may need version check

---

### Phase 6: Snapshot & Large Selection Actions
**Estimated: 0.5-1 session**

Implement the explicit opt-in actions for SkippedLarge entries.

**"Snapshot anyway..." Flow:**
- [ ] Confirmation dialog: "This selection has {N} elements and may take time to capture. Continue?"
- [ ] On confirm: raise ActionEventHandler to read current selection IDs
  - [ ] If selection hasn't changed (count still matches): capture IDs, convert SkippedLarge → CapturedIds
  - [ ] If selection has changed: notify user "Selection has changed since this entry was recorded"
- [ ] Apply LargePolicy setting:
  - [ ] Full capture: store all IDs
  - [ ] Truncated capture: store first N IDs (N = LargeThreshold), record TotalCount
- [ ] Update UI to reflect new entry type

**"Save as Selection Set..." Flow:**
- [ ] Raise ActionEventHandler to get current selection
- [ ] Prompt for selection set name (simple input dialog or Revit's built-in)
- [ ] Create `SelectionFilterElement` via Revit API (Transaction required)
- [ ] Handle errors: name collision, transaction failure
- [ ] Show success notification

**Edge Cases:**
- [ ] User clicked off since the SkippedLarge entry was created → selection is different → warn
- [ ] Document has been modified (elements deleted) → partial capture + warning
- [ ] Revit Selection Set name conflicts → append number or prompt for new name

---

### Phase 7: Error Handling & Polish
**Estimated: 1 session**

Harden all code paths against crashes. No unhandled exception should crash Revit.

**Command-Level Error Handling:**
- [ ] `ToggleWindowCommand.Execute()` — try/catch, TaskDialog on error, return Result.Failed
- [ ] `RestoreLastCommand.Execute()` — try/catch, TaskDialog on error
- [ ] All ActionEventHandler callbacks — try/catch, log + notify on error

**UI Error Handling:**
- [ ] SelectionHistoryWindow button handlers — try/catch per handler
- [ ] Settings panel input validation (clamp values to valid ranges)
- [ ] Handle window close while restore is in progress

**Event Lifecycle:**
- [ ] Unsubscribe SelectionChanged in App.OnShutdown()
- [ ] Stop debounce timer on shutdown
- [ ] Close history window on shutdown
- [ ] Handle DocumentClosing/DocumentClosed events — clean up per-document history
- [ ] Handle application closing — graceful cleanup

**Revit API Edge Cases:**
- [ ] Document becomes read-only (worksharing) — restore still works (SetElementIds doesn't modify doc)
- [ ] View changes during restore — SetElementIds applies to active view
- [ ] Zero-document state (all documents closed) — disable capture, show empty state in window

**Resource Cleanup:**
- [ ] FilteredElementCollector disposal (if used anywhere)
- [ ] Event handler unsubscription in window Closed event
- [ ] DispatcherTimer stop in window Closed event

---

### Phase 8: Multi-Target Build & Testing
**Estimated: 1 session**

Verify all 4 Revit versions build and function correctly.

**Build Verification:**
- [ ] Debug.R23 (net48) — builds clean, 0 errors, 0 warnings
- [ ] Debug.R24 (net48) — builds clean
- [ ] Debug.R25 (net8.0-windows) — builds clean
- [ ] Debug.R26 (net8.0-windows) — builds clean
- [ ] Release.R23 — builds clean
- [ ] Release.R24 — builds clean
- [ ] Release.R25 — builds clean
- [ ] Release.R26 — builds clean

**AddInManager Testing Setup:**
- [ ] Configure post-build copy target (`DeployToRevitAddins` → `_workspace\AddinManagerTest\SelectionHistory\`)
- [ ] Per-version test folders: R2023, R2024, R2025, R2026
- [ ] BamlHelper wired for AddInManager compatibility

**Manual Testing Matrix:**

| Test | R24 | R26 | Status |
|------|-----|-----|--------|
| Window opens/closes | [ ] | [ ] | |
| Small selection captured (<300) | [ ] | [ ] | |
| Medium selection captured (301-2000) | [ ] | [ ] | |
| Large selection skipped (>2000) | [ ] | [ ] | |
| Restore selection from entry | [ ] | [ ] | |
| Restore with missing elements | [ ] | [ ] | |
| Pin/Unpin entry | [ ] | [ ] | |
| Clear non-pinned entries | [ ] | [ ] | |
| Rename entry | [ ] | [ ] | |
| Debounce: rapid clicks → single entry | [ ] | [ ] | |
| Suppression: restore doesn't create new entry | [ ] | [ ] | |
| Document switch → history switches | [ ] | [ ] | |
| Document close → history cleared | [ ] | [ ] | |
| Snapshot anyway on SkippedLarge | [ ] | [ ] | |
| Settings changes take effect | [ ] | [ ] | |
| RestoreLastCommand keyboard shortcut | [ ] | [ ] | |
| About dialog | [ ] | [ ] | |

**Performance Validation:**
- [ ] SelectionChanged handler timing: <10ms typical, <50ms worst case
- [ ] Debounce settling: selection committed ~300ms after last change
- [ ] Restore timing: SetElementIds completes without UI freeze for <2000 elements
- [ ] Memory: verify bounded by expected formula (cap * threshold * 8 bytes)

---

### Phase 9: App Store Preparation
**Estimated: 1-2 sessions**

Prepare bundle for Autodesk App Store submission.

**Bundle Structure:**
- [ ] Create `PackageContents.xml` with correct metadata
  - [ ] Real ProductCode GUID
  - [ ] AppVersion matches AssemblyInfo (1.0.0.0)
  - [ ] ComponentEntry for each Revit version (R23/R24/R25/R26)
  - [ ] OnlineDocumentation URL filled in (not empty)
- [ ] Create `Build-AppStoreBundle.ps1` (same pattern as PBR/POC)
- [ ] Verify no .pdb files in bundle
- [ ] Verify no test/dev DLLs in bundle
- [ ] Verify no .NET Core 2.1 branch DLLs in net48 output

**Security & Compliance:**
- [ ] `dotnet list package --vulnerable` returns zero results
- [ ] DLL audit script (`_workspace\scripts\full-scan.ps1`) passes on bundle
- [ ] No debug/test features in Release build (wrap in `#if DEBUG`)
- [ ] Privacy policy link accessible (About dialog → pixeltools.us/privacy)
- [ ] SBOM generated per release
- [ ] Vuln scan report archived with bundle
- [ ] AV binary scan before submission

**Assets:**
- [ ] Proper ribbon icons (16x16 and 32x32) — not placeholder
- [ ] App Store listing icon
- [ ] App Store screenshots
- [ ] App Store description text

**Public Repo Prep:**
- [ ] CLAUDE.md in .gitignore
- [ ] push.ps1 in .gitignore
- [ ] No hardcoded local paths in committed code
- [ ] No ClientId GUIDs that link to publisher account in committed code
- [ ] README.md with feature description and usage
- [ ] LICENSE file
- [ ] DEVLOG.md with development milestones
- [ ] Run `public-repo-audit` prompt before first push

**Version Alignment:**
- [ ] AssemblyVersion: 1.0.0.0
- [ ] AssemblyFileVersion: 1.0.0.0
- [ ] PackageContents.xml AppVersion: 1.0.0.0
- [ ] All ComponentEntry versions: 1.0.0.0

---

### Phase 10: Release
**Estimated: 0.5 session**

- [ ] Final build: all 4 Release configs clean
- [ ] Final manual testing pass (at least R24 + R26)
- [ ] Bundle zip created via Build-AppStoreBundle.ps1
- [ ] Security audit (run `public-repo-audit` prompt)
- [ ] Submit to Autodesk App Store
- [ ] Tag release: `v1.0.0.0` on master
- [ ] DEVLOG.md entry: launch milestone
- [ ] Update pixeltools-website with new product listing (if applicable)

---

## Test Plan

### Unit Tests (SelectionHistoryService)

| Test | Setup | Expected |
|------|-------|----------|
| TS1: Add entry | Empty history | Entry added, GetHistory returns 1 entry |
| TS2: Eviction at cap | 50 entries + 1 new | Oldest non-pinned removed, count stays at 50 |
| TS3: Pinned survives eviction | 50 entries, oldest is pinned | Second-oldest removed instead |
| TS4: Pinned cap | 20 pinned + pin another | Oldest pinned converted to unpinned |
| TS5: Clear non-pinned | 10 entries, 3 pinned | 7 removed, 3 remain |
| TS6: Consecutive duplicate skip | Same selection twice | Only 1 entry created |
| TS7: Per-document isolation | Add to doc A, query doc B | Doc B returns empty |
| TS8: Remove document | Add entries, remove doc | History cleared for that doc |
| TS9: Rename entry | Entry exists | Label updated |
| TS10: Get most recent captured | Mix of Captured and Skipped | Returns most recent CapturedIds |

### Integration Tests (Require Revit)

| Test | Action | Expected |
|------|--------|----------|
| IT1: Small selection capture | Select 5 elements | CapturedIds entry after ~300ms |
| IT2: Large selection skip | Select 3000 elements | SkippedLarge entry (no IDs stored) |
| IT3: Restore selection | Click captured entry | Elements re-selected in Revit |
| IT4: Restore with missing | Delete element, restore | Remaining selected + warning |
| IT5: Debounce | Rapid select/deselect 5 times | Only final selection captured |
| IT6: Suppression | Restore entry | No new history entry created |
| IT7: Document switch | Switch documents | History list changes to other doc |
| IT8: Snapshot anyway | Click on SkippedLarge entry | IDs captured after confirmation |

### Edge Cases

| Test | Scenario | Expected |
|------|----------|----------|
| EC1: Zero documents open | No document | Capture disabled, window shows empty state |
| EC2: All elements deleted | Restore entry where all IDs invalid | "All elements missing" notification, no crash |
| EC3: Very large selection (50k) | Box-select entire model | SkippedLarge + Snapshot disabled unless re-confirmed |
| EC4: Worksharing reload | Elements renumbered | Restore valid subset, warn about missing |
| EC5: Window closed during restore | Close window mid-restore | Restore completes (fire-and-forget), no crash |
| EC6: Rapid window toggle | Open/close/open quickly | Single window instance, no duplicates |

---

## Success Criteria

- [ ] Selecting <= 300 elements creates a Captured entry after debounce
- [ ] Selecting 301-2,000 elements creates a Captured entry after debounce
- [ ] Selecting > 2,000 elements creates a Skipped (Large) entry (no IDs stored)
- [ ] Clicking a Captured entry restores the selection (best-effort, handles missing)
- [ ] SelectionChanged handler is O(1) — does not enumerate IDs or call GetElement
- [ ] Handler timing: <10ms typical, <50ms worst case
- [ ] UI remains responsive during large selection operations
- [ ] Pin/Unpin/Clear/Rename work correctly
- [ ] History cap enforced (oldest non-pinned evicted)
- [ ] Per-document history: switching documents switches displayed history
- [ ] Restore does not create a duplicate history entry (suppression)
- [ ] Works in Revit 2023, 2024, 2025, 2026
- [ ] No unhandled exception crashes Revit

---

## Risk & Notes

### Performance (Critical)
- The SelectionChanged handler is the hottest path. It must be O(1) — no ID enumeration, no GetElement calls, no UI work.
- All expensive work (reading IDs, updating UI) happens AFTER debounce settles and OUTSIDE the handler via ActionEventHandler.
- Memory is bounded by `history_cap * large_threshold * 8 bytes` = 50 * 2000 * 8 = 800 KB max. Trivial.

### ActionEventHandler Pattern (Critical)
- Cannot read `uidoc.Selection.GetElementIds()` inside SelectionChanged handler.
- Must use `ActionEventHandler.Raise(uiapp => { ... })` from Pixeltools.Shared.
- The ActionEventHandler callback executes in the next valid Revit API context (Idling-like).
- There may be a timing gap between SelectionChanged and ActionEventHandler execution — the selection could change in between. Handle gracefully.

### Modeless Window
- Modeless window uses `Show()` not `ShowDialog()` — Revit continues to function.
- All data updates from Revit events must marshal to UI thread via `Dispatcher.Invoke/BeginInvoke`.
- Window must not block Revit's main thread.

### Suppression During Restore
- When restoring a selection programmatically, the SelectionChanged event fires again.
- A suppression flag prevents the restore from creating a new history entry.
- The flag MUST be cleared in a finally block to prevent permanent suppression on error.

### Document Identity
- `DocKey` uses runtime identity (hash or path) — stable within a session only.
- If the same file is closed and reopened, it gets a new DocKey (history is lost). This is acceptable for MVP.
- v2 can use `Document.PathName` + `UniqueId` for cross-session persistence.

### Future: Dockable Panel Promotion
- MVP uses a modeless WPF window for simplicity.
- If users request dockable behavior, promote to `IDockablePaneProvider` in v2.
- This requires GUID registration at startup and `ApplicationInitialized` event handling.
- The SelectionHistoryService and data model are UI-agnostic and won't need changes.

---

## V2 Roadmap (Post-MVP)

- [ ] Persist history across Revit sessions (UniqueId strings + doc identity + SettingsManager)
- [ ] Linked model selection capture (References instead of host-only ElementIds)
- [ ] Dockable panel (IDockablePaneProvider) instead of modeless window
- [ ] "Recipe" entries (filter-based selection rules for intent-based history)
- [ ] Optional category sampling previews (on demand, not automatic)
- [ ] Back/Forward navigation buttons (convenience shortcuts)
- [ ] "Reveal in view" action for hidden/inactive elements
- [ ] Selection set name references (store Revit Selection Set name instead of IDs)

---

*Created: 2026-02-27*
*Status: Not started. All phases pending.*
