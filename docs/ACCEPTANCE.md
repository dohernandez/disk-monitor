# Acceptance checks

Use the relevant checks for the change; do not repeatedly perform a full disk scan.
Use a small disposable tracked folder for scan interactions where possible. Record
what passed, what failed, and what was not exercised. Never lower actual free disk
space just to test an alert: use the pure function/model fixture instead.

## Automated baseline

Build a test app and run its self-test (`task build:check -- --test-build`) as described in
[Development](DEVELOPMENT.md). This checks scanner fixtures, asynchronous collapse,
activity states, free-space boundaries, growth deduplication, partial-root alerts,
cancellation alerts, and timer/preference behavior. It does not prove every manual
check below. For a docs-only edit, verify links and source agreement; no rebuild needed.

## Popup and visual checks

- Launch has an icon only, with native light/dark menu bar tint. No “Disk” title.
- Clicking the drive or its colored badge opens the same popup.
- Outside click, Escape, repeated icon click, and switching apps close it.
- Repeated open/close does not accumulate event monitors or break click handling.
- The popup uses soft charcoal, readable muted text and accents, and a teal header.
  Check scanning labels, partial warnings, settings fields, and buttons for contrast.
- No folder is automatically expanded at fresh launch. Explicit top-five/alert
  navigation may open ancestors; closing/reopening the popup need not reset them.
- Top-five cards show measured candidates, largest first, with no selected ancestor
  alongside a descendant. Clicking the same card twice still navigates correctly.

## Tree and scanning checks

- Footer icons expose Add folder, Scan now/Stop scan, Info, and Settings with tooltips.
  Info returns with Back; settings and existing measurement behavior remain intact.

- Row expansion and its separate scan button do not trigger each other.
- After revealing a largest-folder entry, expand/collapse another folder (including
  an uncached nested folder). Keep the clicked row in view; do not jump back to
  the old reveal target when children finish loading. Explicit reveals target the
  folder header, including when that folder already has many expanded descendants.
- Expand, immediately collapse during loading, and wait: it stays collapsed. Reopen
  works using cached entries. Large directory enumeration does not block the UI.
- Children sort largest first after measurements; unknown sizes follow.
- A small row scan shows activity even when a saved size exists; prior size stays visible.
- A batch shows a spinner for the active root and clocks for waiting roots, also in
  affected descendants/ancestors and top-five cards. Prefix-neighbor paths stay idle.
- No second scan starts while busy. Stop drops the unfinished result, keeps completed
  results, clears queue/activity, and does not itself create a badge warning.
- Missing/unreadable paths are not represented as zero. Partial results show ≥ and
  no delta; an existing complete reading survives a failed scan with its old timestamp.
- Add folder persists across restart; Stop tracking removes the extra root without
  deleting files. Finder/copy-path actions remain functional.

## Settings and alerts

- App updates is the last Settings section; the alert legend follows the threshold controls.

- Current saved values preload. Valid settings apply without restart and survive it.
- Invalid/empty/fractional/out-of-range input does not change timers or saved values.
- Back is bottom right, discards edits; Quit is a footer icon. No duplicate top Back.
- Defaults are 30 seconds and 5 minutes only when there is no valid saved choice.
- Changing intervals replaces both timers; it neither stops nor duplicates a scan.
- Free-space polling alone does not change folder readings. Opening the popup does
  not start a folder scan. Automatic folder ticks skip an existing scan.
- Legend and actual conditions agree: red <10% (configurable); orange <20% (configurable) or growth >=10 GiB; yellow ? for
  incomplete/failed measurements. Red > orange > yellow; no badge means
  no active alert, not guaranteed complete coverage.
- A successful comparable rescan updates growth; low-space alerts update from capacity
  queries. Folder alerts navigate to their row. Unavailable capacity warns.

## Evidence and gaps

During draft development, build and scanner/model self-tests passed, and the user
reviewed successive live versions. The accepted baseline includes the charcoal theme
and loading indicators. This is not an automated end-to-end UI suite. In particular,
self-tests do not cover top-five ranking, save failure, active-process cancellation,
or AppKit event routing. Pure merge protection and legacy Reading decoding now have fixtures.
When changing those areas, add focused coverage or explicitly record manual evidence.

The documentation pass dated 2026-09-18 changes no runtime code or bundle. Existing
compiled-test evidence must not be presented as a fresh build of future edits.

Navigation consistency: Info/Settings retain the footer, hide the large capacity
summary, toggle closed via their own icon, and switch directly via the other icon.
Back returns to the dashboard; leaving Settings without Save discards draft edits.

Partial scan attribution: stderr is parsed under LC_ALL=C. A path-specific du error affects only that path, its ancestors, and descendants; unaffected sibling results are complete. Unrecognized diagnostics conservatively mark the whole scan partial. Complete saved measurements still survive an affected rescan; fresh complete results repair old partial labels without a growth delta. Optional Reading.scanError persists the diagnostic for partial readings (legacy JSON decodes without it). Hover “Partial · scan error” for the cause, or inspect the tracked-root alert. Previously saved partial flags remain until remeasurement; no flags are blindly cleared. Self-tests cover sibling isolation, prefix neighbors, colon paths, global fallback, merge protection and legacy/roundtrip persistence.

Alert categories: red ! for critical free space; orange ! for low free space or large growth; yellow ? for incomplete/failed measurements (including unavailable free-space query). Highest priority wins: red > orange > yellow > none. The same type drives menu badge, per-alert symbol/color and Settings legend. Self-tests cover mixed-alert priority and failed-capacity classification.

## Updates and privacy

- Run `SPARKLE_TOOLS=<build-dir>/sparkle task build:check:signatures`.
  Valid signed fixtures pass; changed installers, unsigned/changed feeds and wrong
  keys must fail. PR CI repeats this with temporary keys on both architectures.
- Verify cache migration preserves data, sets owner-only modes and rejects links.
- Manually check Settings update controls, automatic preferences across restart,
  update UI from a menu-bar app, and upgrade/relaunch while a measurement is active.
  Signature unit tests do not establish these interactive behaviors.
- The installed v1.0.0 app needs a manual upgrade before it can use in-app updates.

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

## Spotlight index tracking

- Fixture tests cover absent/present index paths, largest-folder eligibility and
  persisted exclusions without deleting saved readings. Real Spotlight is not scanned.
- Verify the Settings toggle and Shared caches & tools row on a Mac with an index.
- Root-only access must stay protected/partial, never zero; do not grant privileges
  or rebuild the index as an acceptance shortcut.
- Native toggle/click behavior and successful administrator-owned index measurement
  remain manual checks; scanner registration requires explicit setup consent.

## Integrated protected-folder scanner

- Unsigned source builds report unavailable and cannot register an unsigned/missing helper.
- Release builds must include the signed scanner; missing credentials or helper fail packaging.
- Refresh waits for current availability, opens setup when needed, and otherwise measures.
- No permanent setup link appears under an idle Spotlight row. Settings has only the existing Spotlight toggle.
- A manual access failure opens guided setup; periodic scans never register new helpers.
- One Spotlight toggle controls tracking, scanner registration and scheduling.
- On enables registration; off cancels owned work and unregisters. Rapid on/off preserves the latest choice.
- Startup rechecks enabled Spotlight even with a recent saved size. Off startup never registers.
- Missing approval/access opens guidance; already-granted access does not prompt.
- Updates use the same startup path after restart. No extra scanner/schedule toggle exists.
- Startup preflight never runs du or traverses the index; incompatible helpers receive one internal replacement attempt.
- Signed app/helper mismatch, wrong peer, modified code and arbitrary paths fail closed.
- Tests never register a daemon, request credentials or scan the real Spotlight index.
- With accepted packaging, verify setup, the Spotlight toggle, startup access checks, row refresh,
  Stop, saved result timestamps, cooldown and retry after setup failure.
- Verify no parallel ordinary/privileged scan; late/cancelled results cannot overwrite
  saved readings. Disconnect after measure must not pretend the scan has exited.
- Repeat automatic helper replacement, permission return, restart and disable on both architectures before release.
- Kill only the deliberately tested client during an accepted scan: after relaunch,
  new scans remain blocked with explicit Mac-restart guidance. After a Mac restart,
  the previous boot marker clears. Never perform this against an unrelated process.

September 24 preview evidence (build 7, arm64): the user observed a running scan
followed by “Measurement cancelled”, then disabled the scanner. After disabling,
the registered service and fixed-path du process were absent. This confirms visible
cancellation feedback and final cleanup, not the precise child-exit timing before
unregister or acceptance of the new nested-host integration. Intentional cancellation
now has its own heading in source; no replacement preview was installed.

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

## General protected-folder guidance

- Info shows Folders protected by macOS for all tracked-folder types, not just Spotlight.
- Scroll the full text at normal popup size; Back and footer remain reachable.
- Wording distinguishes partial, protected and historical readings, broad Full Disk
  Access, background approval and launch failure without promising universal access.
- Opening Info performs no authorization, registration or scan. Added folders cannot
  invoke the Spotlight-only administrator operation.

Single-toggle regression fixtures exercise registration → approval → access denial →
ready → unregister, fresh access checks, disabled startup, disable during registration
and disable during measurement. They use injected replies and never register a helper.
CI additionally compiles the actual helper and bridge with a dummy public identity;
no endpoint is executed by that compilation check. Live permission UI remains a
separate manual check; old preview screenshots do not prove the new flow.

Permission-flow fixtures verify bounded automatic replacement, persistent failure
without a retry loop, denial without replacement, return from Full Disk Access,
return from background approval, no activation loop, and off during replacement.
Manual acceptance still required: update from 1.7.2 with Spotlight enabled, approve
only missing OS permissions, return to the app and observe one resumed measurement.
No separate repair, registration or verification buttons should appear.

## Shared folder access and single app bundle

- Readable ordinary folder: scan without a permission prompt or privileged IPC.
- Access denied: request only when interactive; continue after access is available.
- Recheck denied descendants, not just their readable parent; non-permission errors
  do not trigger permission requests. Cancellation/stop-tracking wins over late checks.
- Spotlight follows the same gate; its fixed privileged backend remains internal.
- Installer contains no Contents/Library/Scanner or Disk Monitor Scanner.app.
- Both internal executables retain pinned signatures after installer re-signing.
- ScannerBridge resolves the main app bundle in its no-IPC bundle fixture.
- Live acceptance: upgrade 1.7.2, check old registration replacement, allow Disk Monitor
  only as required by macOS, and verify both ordinary and Spotlight measurement.
  CI and static fixtures do not establish macOS permission attribution or migration.

## Native shared access flow (supersedes prior setup-window acceptance)

- All folder rows use FolderAccess.prepare/measure; the model contains no privileged
  path dispatch. No SpotlightAccess or ProtectedFolderSetup is built.
- Readable, denied, granted-after-denial and cancelled checks use the same gate.
- Pending native approval plus a registration NSError remains pending; no repair loop.
- The privileged measurement returns through the same result application path and
  preserves the helper timestamp and historical administrator-reading compatibility.
- No arbitrary folder is sent through privileged IPC. Native helper fixtures remain.
- Manually verify ordinary folder and Music consent, native background notification,
  returning from FDA settings, an actual protected index measurement, cancellation,
  off during a pending check and upgrade from 1.7.3 with the old client registration.
- Verify no separate access window opens, no duplicate scan starts, and denied access
  preserves saved values. These live checks are not established by fixture success.

## Nix store measurement

- A present or previously measured `/nix/store` appears as a normal cache row; an
  absent, never-measured store has no placeholder. Existing manually tracked paths
  must not produce duplicate rows or scans.
- Fixture tests inject a temporary store and verify actual ordinary scanning, saved
  bytes, ranking eligibility, exclusion persistence and re-enabling. No real Nix
  store is scanned by these tests.
- Manual UI acceptance: verify size/date, row refresh, expansion and the Settings
  toggle. Sizes represent measured usage, not cleanup estimates.

## Access failure warnings

- A failed folder access check uses the existing row warning icon and tracked-root
  Needs Attention entry, with the actual reason. No separate “Cannot scan folder”
  line appears below the row. Saved complete bytes and date remain unchanged.
- Recovery clears the access failure without erasing an independent scan error.
- Pending permission approval alone does not create a yellow badge. Existing
  Settings actions remain available. Check row layout manually after installation.

- With a timed-out Spotlight connection, verify the existing failure card offers
  Retry scanner and Background settings. The title still reveals the folder.
  Verify a disabled retry during a check and no retry for unconfirmed completion.
  Review settings without changing permissions and confirm the timeout remains
  until an actual response. A permission response must restore the right group.
- Inject repeated connection failures and advance the clock. Check the retry
  delay caps at five minutes, manual retry bypasses the delay, duplicate clicks
  issue one request, and recovery resumes exactly once.

## Large saved histories

- The self-test evaluates alerts and largest-folder ranking three times over 2,000
  temporary saved readings, checks the results and prints elapsed time for comparison.
  Verify one readings publication per root, reranking after new measurements,
  changed limits, roots and labels, and growth invalidation after a partial scan.
  Existing tests cover tracking changes, overlap suppression, deleted paths, warning
  priority and settings persistence. No monitored folders are scanned for this test.
- With a large real history, manually check opening the menu popup and scrolling,
  then expand a folder and navigate from a ranked entry. Fixture timing does not
  establish live rendering latency or mouse behavior.

## Preparation feedback and administrator history

- Refresh a folder: show checking-access activity immediately, then scanning activity
  when measurement starts. Queued siblings stay queued; failure/cancel clears activity.
  Administrator-backed folders use the same label and spinner, with no additional
  “Measuring folder…” or cooldown line beneath the row.
- A preparation connection timeout says “Scan could not start” with the same reason
  in the alert and footer, rather than suggesting missing permission. The full footer
  is available on hover. Partial batches retain their failure/permission outcome.
- Consecutive complete administrator readings show increase/decrease. A cached retry
  keeps the prior delta; failure preserves bytes/date/delta. Changing measurement
  methods starts a new comparison. JSON round-trip keeps these existing fields.
- Fixture checks cover these states without scanning the real index. Native spinner,
  footer hover and live connection behavior still require manual acceptance.

## Startup permissions and upgraded registration

- With recent saved readings and denied access, startup still checks enabled roots
  and opens the existing popup. Permission actions appear together in Needs Attention.
- Approve background access or open Full Disk Access from that area, then return:
  pending access is rechecked and measurement resumes without a second enable switch.
- Library cache preflight checks immediate child directories without following links
  or recursively scanning. Unknown deeper restrictions remain possible.
- Upgrading/moving the app renews registration once; unchanged identity checks access
  without renewal. Failure alone does not create an automatic registration loop.
- Fixtures cover identity change/pending approval, unchanged identity, timeout behavior,
  startup with a recent saved reading, permission visibility and cancellation cleanup.
  Live upgrade/reapproval and launchd resolution still require runtime acceptance.


## Host identity and Settings-return race

- Scanner-enabled releases validate the pinned certificate on the host, bridge and
  reader. An ad-hoc or incorrectly signed host must fail package validation.
- Packaging preserves signed bundle bytes; different version/build requests fail
  before staging. Ordinary unsigned PR installers may still stamp and ad-hoc sign.
- Pair validation checks that the host's designated requirement survives an upgrade,
  as well as both internal executable identities.
- Fixture: approval polling begins a check before Settings returns focus. The
  permission remains pending until completion, no unavailable failure is published,
  no second check is started, and success resumes exactly one measurement.
- Live acceptance after upgrading: approved registration must launch its bundled
  executable and complete access validation/measurement. Test returning during the
  check and confirm no transient unavailable alert. Package tests do not prove this.


## Main-process service ownership

- The internal bridge rejects status/register/unregister with exit 2 and no output;
  the fixture executes these commands without registration or XPC side effects.
- Registration, approval, cancellation and upgrade lifecycle fixtures still pass with
  the same operation replies. Main-app service calls remain off the UI thread and
  return callbacks on the main queue.
- Upgrade a bridge-registered release: existing identity renewal unregisters/re-registers
  from DiskMonitor. Verify launchd resolves the bundled Scanner, the handshake succeeds,
  and a requested scan completes. Do not substitute a longer connection timeout or
  reset global background-task/permission state. Live acceptance is not a build result.


## Startup registration denied before bootstrap

- With a recent saved reading, inject status notRegistered and registration error
  SMAppServiceErrorDomain/1. Startup opens the existing popup and shows background
  approval, without reporting a failed scan or starting measurement.
- Repeated automatic preparation does not register again. Returning from Settings
  can complete registration, validate access and resume the pending folder once.
- The same error number from another domain remains a failure. The raw registration
  status is preserved. Fixtures must not request actual system permissions.
- Live acceptance: upgrade/restart with background execution disabled and verify the
  existing approval action appears; enable it and return. Test FDA independently.

## Scanner launch constraint

- Package validation rejects missing/stale scanner hashes in the daemon plist.
- Helper fixtures launch a disposable scanner under the matching requirement and
  verify rejection under a mismatched requirement. An invalid argument prevents
  service initialization or scanning. Signed release builds repeat this with their
  actual scanner. No login item registration is used by these fixtures.
- Live upgrade: with existing approval, confirm launchd starts the current Scanner
  without a launch-constraint violation and the access handshake completes. Then
  request one measurement. Do not mark this passed based on fixture results.
- Recheck startup with revoked approval using the existing permission flow; no new
  setup window or extra enable switch should appear.

GitHub's macOS runners currently report SIP disabled and execute even the deliberate
wrong-hash case. The test reports kernel rejection as SKIP on that exact condition,
never as a pass. Matching launch and missing/stale package checks still run. On a
SIP-enabled Mac, wrong-hash execution always fails the test; it passed locally with
the installed build 59 scanner. CI cannot replace that security acceptance.

## Applying Full Disk Access changes

- Start with background approval required, approve it, then review Full Disk Access.
  If a return still yields a connection timeout, retain that error and show the
  quit/reopen guidance in the existing Needs Attention entry and footer detail.
- The advice also applies to ordinary denied folders. Opening FDA for Library
  caches supplies context for other pending folders; background approval alone
  must not label failures as an FDA/restart problem.
- A Settings visit must not imply granted access, start a scan or relaunch the app.
  Existing successful checks resume once and clear the advice. Cancelled tracking
  clears it; a fresh app instance checks access normally without stale advice.
- Fixtures cover these transitions. Manual UI acceptance: check text wrapping,
  macOS Quit & Reopen, the fallback power-button quit/reopen, and subsequent scan.
  Permission order alone has not been established as the cause of the live failure.

## Grouped permission requests

- Two folders requiring Full Disk Access show one card, both folder names and one
  settings button. Background approval appears in its own card when also needed.
- A folder appears once; successful access removes only that folder, cancellation
  removes it, and an empty group disappears. Fixtures cover these transitions.
- Permission checks, restart guidance and exactly-once scan resumption are unchanged.
  Manually verify wrapping with several long folder names and each Settings action.

## Pending update reminders

- With daily checks enabled, a scheduled Sparkle update produces a blue menu-bar arrow and popup update card; no manual check is needed to expose a discovered update. Disk warning badges remain independently visible.
- Clicking the card or Show Update opens Sparkle’s existing prompt. Install on Quit keeps the reminder; Skip clears it. A newer version replaces the pending title. An automatic install-on-quit callback also exposes the reminder even without a dialog.
- Verify background discovery, both badge types, download/install-on-quit, skip, relaunch and sleep/wake scheduling in the live app. Isolated tests verify reminder state and updater startup without contacting the feed or installing.

## Spotlight exclusion controls

- Keep portable candidate detection, custom preference compatibility and scan independence fixtures.
- Snapshot fixtures must reject missing/ambiguous identities, handle file URLs and
  parent coverage without prefix collisions, and distinguish an empty verified list
  from a failed read.
- Live release gate: disposable-folder refresh/add/remove round trip, exact before/
  after verification, duplicate basenames, spaces/Unicode, parent exclusions, denied
  Accessibility, focus interruption, stop, and unexpected Settings sheets.
- The section reuses Caches & tools' `FolderChecklist` (checkboxes for defaults, Remove for
  added folders), stays collapsed until opened, and reopens the popover on Settings after
  a change. No fake checkmark, success message or automatic retry may follow an
  unverified result.
- Validate supported macOS versions/locales; unsupported layouts must report Unknown.
  No real cache exclusions or reindexing for tests. Build/fixtures do not establish
  live automation acceptance. See SPOTLIGHT-AUTOMATION.md for the current limitation.
- Test build only: `--spotlight-exclusion-test` fixtures: dispatch precedes normal startup;
  no timers, scans, tracked roots or readings file; isolated preference suite removed
  on cleanup; changes outside the fixture folder are refused before automation;
  a linked fixture location is refused.
- Without Accessibility, `--run-scenarios` records the denial before opening Settings.

## Fixed protected-folder access status

- Fixtures verify registration enabled → checking, successful preflight → ready,
  request → connecting, bridge response → scanning, complete result → verified.
- Timeout and unconfirmed completion override previous success. A successful folder
  does not hide another folder's permission failure. Late bridge messages cannot
  restore a finished spinner. Cancellation does not verify access or hide uncertainty.
- A fresh FolderAccess has no verified state; startup checks again. Removing tracked
  roots filters their feedback. Ordinary readable folders do not create access cards.
- Existing permission-return and exactly-once resumption fixtures must still pass.
- Manually verify the panel remains below the header while scrolling the folder list,
  shows current folder/time after a real successful scan, and warns after access is
  revoked or the reader cannot connect. Do not grant/reset live permissions merely
  for fixtures. Offscreen example-state rendering verifies layout, not OS permission
  application or live scanner behavior.

## Access feedback dismissal and automatic rechecks

- A first successful scan removes that folder's banner immediately. Cached follow-up
  results and routine preflight stay quiet. A later failure brings the warning back.
- Mixed outcomes keep unresolved folders visible; cancellation does not count as
  verification. Fresh startup begins a new verification session.
- A timer fixture detects a grant without a Settings-return event. Read-only reader
  rechecks use only status/check, never register/unregister/measure. Fixtures verify
  one in-flight poll, conditional restart advice after a failed check, one resumed
  request, and no more polling after recovery.
- Manually grant pending access using System Settings opened independently. Confirm
  the app rechecks within roughly five seconds when idle, resumes once if usable,
  and suggests quit/reopen if access still fails. macOS reapproval and restart remain
  manual acceptance; do not reset working permissions just to run this fixture.
