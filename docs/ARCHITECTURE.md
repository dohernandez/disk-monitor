# Architecture and data

Stable baseline: version 1.0.0, 2026-09-22. Measurement/runtime code is in
[`main.swift`](../main.swift), with updates in [`Updates.swift`](../Updates.swift);
packaging is in [`taskfiles/build/scripts/build.sh`](../taskfiles/build/scripts/build.sh) (`task build:app`).
Use symbol names below to navigate, since line numbers change.

## Source map

| Symbol | Responsibility |
|---|---|
| `Palette`, `sizeText`, `intervalText` | Theme and formatting |
| `Reading`, `Root`, `Saved` | Codable persisted data |
| `DiskAlert`, `diskSpaceAlert` | Alert representation and free-space thresholds |
| `Scanner`, `ScanResult` | Owned `du` process, parsing, cancellation |
| `Model` | Published state, timers, serial scan batch, directory cache, ranking, persistence |
| `ScanActivityIndicator`, `FolderRow` | Tree and per-path activity |
| `LargestFolders`, `AlertPanel` | Cached rankings and attention panel |
| `RefreshSettings`, `Dashboard` | Settings and 440 × 690 point popup |
| `StatusBadgeView`, `AppDelegate` | AppKit status item, badge, popup lifecycle |
| `tests/TestModes.swift` (test builds only) | `--self-test` fixture scanner/model regression checks, `--updater-self-test`, `--diagnostics`, `--show` |

`Updates.swift` owns Sparkle startup, preferences and the Settings update controls.

## Lifecycle and threads

The normal entry point creates NSApplication and AppDelegate. Model initialization
loads preferences and saved readings, queries filesystem capacity, and schedules
both timers on the main run loop in common mode. AppDelegate creates an accessory
app (no Dock icon), status item, and transient NSPopover hosting the SwiftUI dashboard.
After 0.6 seconds it calls `scanMissingRoots`. In test builds, `--show` additionally opens the popup.

Model owns observable state. The UI and timer callbacks call it on the main thread.
`scan` sets its busy flag before dispatching one serial root loop to a utility queue.
The loop announces each active path on the main queue, calls Scanner, then applies
results with `DispatchQueue.main.sync`. Final cleanup clears activity and refreshes
capacity. Do not move that synchronous dispatch into a main-thread caller.

`loadChildren` separately enumerates directory entries on a utility queue and publishes
its result on the main queue. Expansion state belongs only to `toggle` and `reveal`;
read completion does not change it. Scans invalidate directory caches beneath the
scanned root and reload expanded directories. `revealRequest` changes even when the
same path is selected twice so repeat navigation works.

AppDelegate installs local/global mouse monitors only while the popup is shown.
Escape, outside clicks, deactivation, and icon toggle close it. Closing removes
monitors; termination also cancels the scanner. The popup is forced dark via both
NSAppearance and SwiftUI color scheme; this does not force the menu bar appearance.
The template drive icon uses AppKit tint. A separate 13-point yellow/orange/red badge has
`hitTest` returning nil, so clicking it still activates the status button.

## Measurement pipeline

`Scanner.scan` invokes `/usr/bin/du` with separate arguments `-k -d 2 <path>`.
There is no shell interpolation. It drains stdout through a pipe and directs stderr
to a disposable file to avoid blocking on a full error pipe. It waits for exit,
parses the first tab on each output line, and multiplies KiB by 1,024.
A nonzero exit returns available values plus path-scoped errors (display excerpts up to 600 characters).
Cancellation discards all values from the unfinished process.

Depth 2 limits output, not traversal: totals still require walking all contents.
Each batch is serial and excludes nonexistent roots. While busy, additional scan
requests return immediately; periodic ticks are skipped. Stop cancels the active
process and prevents the remaining roots from starting. Earlier completed roots
remain saved. This is not a persistent task queue.

When applying results:

- An incomplete result cannot overwrite an existing complete reading.
- A new incomplete result stores a lower bound with `incomplete=true`, no `previous`.
- A successful result records the old byte count only if the old result was complete.
- Known path errors affect that path, ancestors and descendants, not siblings; unrecognized errors apply to the full scan. Partial readings retain scanError and their own dates.
- Results save after each root. The footer's latest time is batch progress, not proof
  that every visible path was measured at that time.

`refreshCapacity` calls FileManager's filesystem attributes for the home directory.
It does not run `du` or shell `df`. Failure sets capacity to zero and produces an alert;
the previous free number may remain in the header (a known limitation).

## Timers and rankings

`diskRefreshSeconds` defaults to 30 (range 5–3,600).
`folderRefreshSeconds` defaults to 300 (range 60–86,400); the UI accepts minutes.
`scheduleTimers` invalidates both previous timers. `configureIntervals` validates
before saving and rescheduling. Timers use weak model captures. There is no sleep/wake
scheduler or exact wall-clock guarantee. Opening the popup queries capacity only.

`largestFolders` selects measured direct children of Projects (excluding the worktree
container), direct children of Projects/worktree and Library/Caches, other default
cache roots, and added roots. It sorts by bytes descending, path for ties, suppresses
ancestor/descendant overlap, and takes five. Partial readings are eligible and labeled.
It is not the globally largest five paths. `children` sorts by bytes, unknown sizes
last, then natural title order. Neither calculation starts a scan.

`alerts` combines free-space status, incomplete/failed tracked-root scans, and >=10 GiB
growth in complete cached readings. Growth candidates are sorted by delta and
ancestor/descendant duplicates suppressed. A fresh successful scan may clear a growth
alert if the new pair no longer crosses the threshold. There is no acknowledgement,
hysteresis, notification, or time-series history. Errors from manually scanned nested
rows appear in that row, but the scan-warning badge loop covers tracked roots only.

## Persistent state

| Storage | Data |
|---|---|
| `~/Library/Application Support/DiskMonitor/readings.json` | `Saved`: `readings` dictionary keyed by absolute path; `extras` array |
| App UserDefaults, bundle ID `local.darien.diskmonitor` | `diskRefreshSeconds`, `folderRefreshSeconds` as integers |
| Memory only | Expanded rows, directory cache, latest failed-scan errors, queue, selected reveal, settings edits |

Each Reading has `bytes: Int64`, optional `previous: Int64`, `date: Date`, and optional
`incomplete: Bool` and optional `scanError: String`. Root has `path` and `title`; its identity is the path. JSON uses
Foundation's default Codable Date representation (seconds since the reference date,
not an ISO string). Absence of `incomplete` is treated as a complete legacy reading.
Writes are atomic, but there is no schema version, backup, or migration framework.
Read/decode failures are silently ignored through `try?`; save failures set footer status. Never rely on that
behavior as a safe migration strategy. Preserve a backup before changing the format.

## Known boundaries and follow-ups

These are documented limitations, not authorization to change the accepted behavior:

- No pruning of stale readings for deleted paths or stopped-tracking roots. Old
  readings may remain in rankings or growth alerts. Growth has only one previous value.
- Partial reading diagnostics persist in scanError. A
  failed rescan retaining a complete result can still lose its new error indication on restart.
- Deeper directory readings are not refreshed by an ancestor's depth-2 output. Scan
  the deeper row or add it as a tracked root. Overlapping roots may repeat traversal.
- No scan timeout, resource budget, bounded stdout buffer, or exclusion list. `du`
  output is buffered in memory. The scanner assumes tab/newline-delimited paths;
  filenames containing newlines are not robustly handled.
- Physical reclamation cannot be inferred by summing APFS clones, overlapping paths,
  or separately scanned hardlinks. Nix store uses the ordinary folder scanner; Docker reports host files only.
- Protected-folder access can fail. There is no Full Disk Access onboarding flow.
- Top-five, save-failure, popup events, and visual contrast
  lack dedicated automated coverage. Self-tests do not constitute full UI validation.
- Version 1.0.0 sets both bundle metadata and the Swift deployment target to macOS 15.
  Native arm64 and x86_64 builds are validated separately by CI.
- CI packages signed updates and DMGs; there is no launch-at-login, notarization, or multi-volume UI.

Partial scan attribution: stderr is parsed under LC_ALL=C. A path-specific du error affects only that path, its ancestors, and descendants; unaffected sibling results are complete. Unrecognized diagnostics conservatively mark the whole scan partial. Complete saved measurements still survive an affected rescan; fresh complete results repair old partial labels without a growth delta. Optional Reading.scanError persists the diagnostic for partial readings (legacy JSON decodes without it). Hover “Partial · scan error” for the cause, or inspect the tracked-root alert. Previously saved partial flags remain until remeasurement; no flags are blindly cleared. Self-tests cover sibling isolation, prefix neighbors, colon paths, global fallback, merge protection and legacy/roundtrip persistence.

Alert categories: red ! for critical free space; orange ! for low free space or large growth; yellow ? for incomplete/failed measurements (including unavailable free-space query). Highest priority wins: red > orange > yellow > none. The same type drives menu badge, per-alert symbol/color and Settings legend. Self-tests cover mixed-alert priority and failed-capacity classification.

Menu bar recovery: AppDelegate is retained across app.run. DiskMonitor-status is the stable autosaveName; its own preferred-position key is seeded to 0 only when absent. The September 21 missing-icon incident was resolved by repositioning away from the notch, confirmed by the user; the lifetime guard alone did not resolve it. Launch --diagnostics logs startup and item geometry to /tmp/DiskMonitor-launch-diagnostic.jsonl. Match PID/time and compare frame to NSScreen.auxiliaryTopRightArea; isVisible alone is insufficient. Command-drag preserves the user’s chosen position. Do not reset global preferences or other apps.

## Update and local-state security

`Updates.swift` owns one Sparkle controller, started only by AppDelegate. It binds
Settings directly to Sparkle's KVO preferences. Measurement timers are independent.
The updater delegate postpones requested relaunches while measurements are active.
The framework uses the public key and verification requirements in Info.plist; see
[Releasing](RELEASING.md#signed-in-app-updates) for signing, hosting and trust boundaries.

State directories use 0700 and files use 0600, including migration of existing files.
Final state paths reject symbolic links; private files also reject hard links and
unexpected ownership. Parent Application Support permissions are not changed.
This protects against other local users, not another process already running as the
same user or an administrator. Diagnostic subprocess error files are created at 0600.

`PrivateReadings` tightens directory/file modes on load and writes through an
exclusively created 0600 temporary file followed by atomic rename. Save failures
are visible in the footer. Self-test Model instances use temporary state URLs.

Permission-only scans: confirmed `du` permission denials show “Protected by macOS”
(or “Partial · protected contents” when a lower-bound size is available). They do
not trigger the menu-bar ? badge. Mixed, unknown and other scan failures still warn;
free-space and growth thresholds are unchanged. Classification uses all diagnostics
before display truncation. Legacy partial readings require a fresh scan before
suppressing their warning. No filesystem permissions are changed.

## Portable tracked folders

Fresh installations detect existing common cache directories and ask the user to
choose a Projects folder. A legacy saved YeagerAI Projects reading is preserved
as the project root; new installations do not assume that layout. Changing Projects
replaces the root without deleting measurements. Right-click any tracked root to
stop tracking; exclusions persist across restarts and Add folder can restore a root.
Stopped roots no longer contribute to scans, alerts or rankings unless covered by
another tracked ancestor. Manually added missing folders remain visible as Not found;
saved sizes are explicitly labelled when their folder is missing.

Saved JSON adds optional projectPath and excludedPaths fields. Old JSON decodes
without them; older app versions ignore them (and may show default folders again).
No files are deleted and no preferences or permissions reset. Regression fixtures
cover an empty/default home, selection, duplicate prevention, missing custom paths,
restart persistence, legacy migration and removal from alerts/rankings.

## Folder settings

Settings → Tracked folders configures the largest-folder count (1–50, default 5),
multiple project roots with editable labels, detected default-cache toggles and
custom cache roots. These controls save immediately, separately from refresh
interval edits. Project labels save with Rename or Return. Remove stops tracking
without deleting measurements or files. The top list ranks measured children across
all project roots, worktree children, Library cache children and configured cache/extra
roots, suppressing overlapping parent/child entries as before.

Optional saved fields projects, customCaches and largestCount preserve old JSON
compatibility. With projects absent, the old projectPath or legacy saved YeagerAI
root remains active; an explicitly empty projects array means no project roots.
Existing readings, extras, exclusions and intervals are preserved. Older app versions
ignore the new fields and cannot reproduce multiple-root/count settings on rollback.
Fixture checks cover migration, multiple roots, label/count persistence, boundaries,
custom caches, duplicate prevention and ranking across roots. Native folder-picker
and Rename/Remove click behavior still require manual acceptance.

## Percentage free-space alerts

SpaceThresholds defaults to 10% critical and 20% warning of the monitored home
volume's capacity. Whole-number settings require 1 ≤ critical < warning ≤ 100.
UserDefaults keys criticalFreePercent and warningFreePercent persist the pair;
invalid saved pairs fall back together to defaults. Existing installations adopt
these defaults instead of the old fixed-byte thresholds. Readings and intervals
are unchanged. Save alert thresholds applies immediately, including the menu badge.
The settings preview and saved legend show equivalent binary-formatted storage;
unknown capacity shows unavailable, never a fabricated zero threshold. Folder
growth remains 10 GiB and measurement-warning priority is unchanged.

## Spotlight index tracking

Shared caches & tools includes Spotlight index when
`/System/Volumes/Data/.Spotlight-V100` exists or has a saved reading. Its Settings
checkbox enables/disables tracking like other detected caches; disabling keeps saved
measurements. The path is injectable for fixture tests; tests never scan the real index.

Scans use the existing serial, cancellable directory scanner. Root ownership can
prevent measurement even with Full Disk Access. Permission-only failures display
Protected by macOS (or a partial lower bound), not zero, and do not raise the
measurement-warning badge. The optional scanner integration is described below; ordinary scans never escalate. Previously complete readings remain saved on failure. A full
index scan can be expensive because it may contain millions of files.

Nix store (`/nix/store`) is a detected cache row using the normal access, scan,
refresh, expansion and saved-reading flow. It reports the directory’s measured
allocated size, not reclaimable space or a sum of Nix dependency closures. Settings
can stop or resume tracking without deleting readings. No Nix cleanup is performed.

## Shared folder access and measurement

`FolderAccess` owns the access and measurement flow for every folder. The model
prepares a batch, then calls the same `measure(root)` operation for each allowed
root. Startup reconciles required resources; enabling a tracked folder and manual
refresh use the same gate. There is no Spotlight-specific access controller or
setup window.

Ordinary filesystem access lets macOS display native consent prompts. A denial is
shown in Needs Attention and preserves complete saved measurements. EPERM does not
prove Full Disk Access is missing. The permission action can open System Settings when the user
chooses; the app never imitates a macOS permission dialog or opens an unsolicited
Full Disk Access window. Returning from Settings rechecks pending folders through
the same gate and resumes them in the single scan slot.

`PrivilegedFolderReader` is internal I/O for the existing fixed administrator-owned
index. It contains no views or permission UI. The signed, argument-free helper
retains the tested measurement, cancellation, timeout, authentication and safety
checks. Arbitrary paths are not passed to privileged code. Ordinary folders use the
normal cancellable directory scanner. Both return one `FolderAccess.Result`; the
model applies the same saved-reading/error rules. Elevated summaries retain their
actual timestamp and do not create cross-method growth deltas.

Registration awaiting native background approval is a pending permission state,
even when register returns an error. It must not trigger an unregister/register
repair loop. The internal bridge now has signing identifier
`local.darien.diskmonitor.scanner.client`, distinct from the removed nested app's
identifier. The one-time old-client migration and resource release are internal;
there is no second enable switch or repair workflow. Package signatures still pin
the dedicated release certificate. This is one Disk Monitor.app.

Unknown scan completion continues to block new expensive scans and updater relaunch
until completion is confirmed or the Mac reboots. Cancellation never implies that
an unobserved privileged process has stopped. Release package and fixture checks
do not establish live native permission, migration or update acceptance.

Permission behavior follows [Apple's SMAppService example](https://developer.apple.com/forums/thread/802443),
[Apple's guidance on ambiguous permission errors](https://developer.apple.com/forums/thread/114452)
and [DaisyDisk's documented native prompts and Full Disk Access settings](https://web.daisydiskapp.com/guide/full-disk-access).

## Deleted growth candidates

Free-space refresh and completed scan batches asynchronously check saved growth
candidates with metadata-only lstat calls. ENOENT/ENOTDIR confirms absence;
permission and I/O failures do not. Confirmed absent paths stop producing growth
alerts and leave the largest-folder ranking. Their saved bytes/date remain; an
optional `missing` field persists this state and the old comparison is cleared.
A successful scan of a recreated folder establishes a new baseline before growth
can be reported again. Legacy readings decode without the optional field. A late
validation result cannot overwrite a newer reading. No monitored file is changed.
Fixture checks cover deletion, retained history, restart, recreation and error
classification; live UI behavior remains a separate manual acceptance check.

Access-check failures feed `Model.measurementError` alongside scan errors. Folder
rows and tracked-root alerts use this same diagnostic, preserving saved bytes and
dates. A recovered access check clears only its own failure; independent scan errors
remain until measurement resolves them. Permission approval states retain their
existing Settings actions and do not by themselves create measurement warnings.

## Dashboard calculation cost

Each root publishes a single batch of readings, diagnostics and protected paths
on the main thread. It still saves after each root. The model retains the displayed
ranking and the readings that meet the growth threshold. Assigning or editing
readings invalidates both. The ranking also compares project, detected cache and
extra roots (including labels) and the configured row count before reuse.

Tracking and overlap checks still run against current roots for growth alerts.
Free space and access warnings use the current values on each evaluation.
No derived state is written to disk.

## Scan preparation and measurement history

The shared access gate reports the root being prepared. Its row and ranking card
show a checking-access spinner, with other batch roots queued; activity clears on
failure or cancellation before measurement. All readers use this shared row state;
there is no additional reader-specific activity line below a folder. Failures recorded during preparation
use “Scan could not start” in Needs Attention. Footer outcomes distinguish launch
failure, pending permission, completed scans with errors and successful completion;
hover the footer to read its full diagnostic.

Administrator readings compare consecutive complete measurements from the same
method. A repeated cached timestamp keeps the previous comparison rather than
manufacturing “No change”; failures keep the complete bytes/date/previous value.
Switching between ordinary and administrator measurements starts a new baseline.
Existing Reading fields persist this history in readings.json, with no schema or
storage-location change. Restarting/upgrading keeps that file and preferences.

## Startup access preflight

Every startup checks enabled roots independently of saved reading age. The normal
popup opens if a root is blocked; existing Needs Attention shows permission actions
for all pending roots, including manually requested children. No separate setup
window or second enable switch is added. Startup reuses its check results instead
of immediately retrying interactive registration through the scan path.

Library/Caches preflight opens its immediate nonsymlink child directories and reads
one directory entry, because the parent alone may be readable. This runs on the
utility queue and does not recursively walk caches or measure their sizes. Deeper
restrictions can still be discovered during scanning. There is no supported public
API for reading the Full Disk Access checkbox; actual denied access offers Settings,
without treating every restriction as a missing grant. Background approval uses
SMAppService status. Native macOS prompts may occur during the startup reads.

The privileged reader records the app path and CFBundleVersion after successful
registration or a requiresApproval result. A changed identity renews this app's
registration once before access validation, respecting owned-scan cancellation and
unknown-completion guards. This covers signed release upgrades and moved apps;
unchanged local rebuild version/path does not establish a changed identity. A
connection timeout alone never triggers an unregister/register retry loop.


## Scanner host signing and permission-return ordering

The single Disk Monitor.app and its two internal scanner executables use the same
stable release certificate. BundlePolicy validates all three identities before IPC.
Release packaging preserves the signed host and final metadata; it cannot replace
the host signature with an ad-hoc signature or silently restamp a signed release.
This addresses the unstable host identity used for SMAppService bundle resolution.
The certificate is self-signed, not Apple Developer ID or notarization; live launch
and upgrade acceptance remain separate from package validation.

When approval polling is already checking access, returning from System Settings
joins that reconciliation. It does not report the temporary not-ready state as
“Folder reader is unavailable”. A successful check resumes the pending folder once;
a failed check retains its actual error. Startup checks, native prompts and the
existing Needs Attention permission actions are unchanged.


## Service registration owner

PrivilegedFolderReader calls SMAppService status/register/unregister from the main
DiskMonitor process after package validation, on a utility queue; completion returns
to the main queue. The secondary ScannerBridge signing identity is only the mutually
authenticated XPC client. It rejects service-management commands before IPC begins.
Bundle.main resolving to the containing app did not establish that the calling
process had the main app's signing identity. Registration now has both the containing
bundle and its main process identity, matching the working preview's registration
ownership and Apple's normal app-owned SMAppService pattern.

The existing version/path registration renewal migrates the previous bridge-owned
registration on upgrade. Approval checks, permission actions, scan scheduling,
10-second connection deadline and 15-minute measurement budget remain unchanged.
Live launch after the signed upgrade must still be recorded separately from fixtures.


A background registration rejected with SMAppServiceErrorDomain/code 1 and status
notRegistered is also pending approval. Keep the actual service status intact, but
surface the existing background-approval action during startup. Automatic checks
only poll while waiting; returning from Settings may retry registration once, then
validate access and resume the pending folder once. Other domains/codes remain
failures. This handles a disabled background item after upgrade renewal without
adding permission UI or changing ordinary folder access checks.

## Explicit scanner launch constraint

The daemon plist's `SpawnConstraint` pins the scanner signing identifier and final
CodeDirectory hash. Build generation runs after signing Scanner and before signing
the containing app; packaging rejects a missing or mismatched constraint. This
makes the intended executable explicit to SMAppService instead of relying on its
automatically derived requirement for a self-signed bundle. The hash changes with
the binary; existing version/path renewal re-registers the updated plist.

On the affected Mac, build 59 was approved but launchd killed Scanner with
`c[5]p[1]m[1]e[0]` (spawn constraint mismatch), before any measurement. Kernel launch
fixtures accept the pinned executable and reject an incorrect hash, with an argument
that exits before service initialization. These checks do not prove SMAppService's
live upgrade registration; that acceptance remains required. Permission logic,
certificate trust, IPC authentication and measurement deadlines are unchanged.

## Full Disk Access restart guidance

The existing access card and Info text explain macOS's Quit & Reopen step. Returning
from a Full Disk Access visit still rechecks access through the shared gate. If a
pending folder remains denied or its reader fails to connect, its existing message
includes conditional advice to quit/reopen Disk Monitor. The underlying error is
retained; visiting Settings is not treated as proof that permission was granted or
that restart is certainly the cause. Background-approval visits alone do not add
this advice. It clears when access succeeds, tracking is cancelled or the app exits.
No restart flag is persisted and no automatic restart or permission reset occurs.
Startup retains its normal checks of all enabled folders before scanning.

Permission requests are presented as one card per required permission: background
approval and Full Disk Access. Each card lists its affected pending folders and
has one Settings action. This grouping is derived from the existing per-folder
requirements; access checks, Settings-return handling and scan resumption remain
per folder. Recovery or cancellation removes only the affected folder from its group.

Pending updates use Sparkle’s standard-user-driver gentle reminders and updater callbacks. A separate blue menu-bar arrow coexists with disk warning badges; a popup card and Settings action open the existing Sparkle prompt. Install-on-quit state comes only from Sparkle’s callback. No extra polling, forced restart, permission prompt or custom installer is added; daily scheduling and signed-feed/download verification remain Sparkle-owned.

## Spotlight exclusion controls

`Model.spotlightSuggestedCaches` continues to derive portable candidates independent
of scan tracking. The old `spotlightCustomSuggestions` key is preserved for custom
folder choices, not exclusion state. No saved preference proves a macOS exclusion.

`SpotlightExclusionControls` serializes explicit refresh/add/remove actions through
`SpotlightPrivacyAutomation`. Native Accessibility queries and actions operate
System Settings; no AppleEvents, sudo, private database writes or scanner changes.
`SpotlightPrivacySnapshot` requires exact row identities and handles parent coverage.
Mutations compare the entire before/after list, then reopen for persistence checking.
Errors invalidate the snapshot instead of presenting missing data as unchecked.
`SpotlightExclusionSettings` sits in Settings and reuses `FolderChecklist`, the same view as
Caches & tools; the state comes from the root scanner's read-only exclusion list. After a
change, the app reactivates and reopens the popover on Settings. No new process or separate
app is installed. Live AX layout and path
availability are a release gate; see [automation notes](SPOTLIGHT-AUTOMATION.md).

## Current-session access feedback

`FolderAccess` records in-memory observations for the privileged reader, Library
caches and folders that encounter a permission requirement. Existing preflight
and result callbacks update these observations. Pending access has a separate
lightweight recheck timer, described below.
`PrivilegedFolderReader.measure(onStarted:completion:)` exposes the existing bridge
`measuring` event once per request. That event means connected/request dispatched,
not proof of a successful filesystem traversal. Only a returned root value without
a scan error produces verified feedback. Cached reader replies retain their actual
measurement time; saved readings JSON is never used as permission evidence.

`FolderAccessStatusPanel` sits outside the dashboard ScrollView. Failed/uncertain
states take priority, then scans in progress and checks; other folders are summarized.
Observations are filtered to tracked roots/descendants. Request cancellation keeps
unconfirmed evidence visible; a new app instance starts without verified evidence.
No observation is persisted and none controls registration, permission requests,
scan resumption, timers or cancellation.

### Pending-access refresh and banner dismissal

`verifiedPaths` suppresses a folder's banner after its first complete scan for this
process lifetime, including routine subsequent checks/scans. A new failure clears
that suppression. Pending warnings for other folders remain visible. Cancellation
preserves existing verification but cannot verify an unfinished operation; uncertain
reader completion always overrides suppression. Disabling tracking clears its state.

`FolderAccess` owns a five-second timer only while non-background access requests
are pending. It uses normal directory probes and `PrivilegedFolderReader.recheckAccess`
(status plus access check only). No periodic registration, unregister, measurement
or restart is performed. The existing one-second background-approval polling remains.
A single-flight guard skips concurrent preflight/reader work; cancellation revisions
and pending membership reject stale results. Real grants resume once through the
existing onGranted/Model queue. The timer stops with no pending requests and pauses
for busy or uncertain readers. A failed bridge connection gets one retry on the
usual cadence. Further automatic probes wait at least 30, 60, 120, 240 and then
300 seconds after consecutive failures, using system uptime. Any access reply
or disabling the reader resets this delay. A confirmed permission request retains
its normal polling interval. The reader stops its one-second timer when neither
background approval nor a measurement is pending.

A pending scanner failure offers Retry scanner and Background settings in its
existing alert. Retry uses the normal reader reconciliation and bypasses the delay.
Only the readiness callback queues a resumed measurement. The alert never offers
retry when completion is uncertain. Opening background settings does not imply
a Full Disk Access review. Persistent failure retains conditional quit/reopen
advice. Enabled registration is never treated as evidence of Full Disk Access.
