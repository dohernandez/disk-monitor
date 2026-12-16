# Disk Monitor usage guide

[Back to overview](../README.md) · [Development and recovery](DEVELOPMENT.md)

## Using the dashboard

The header shows free space on the filesystem containing your home directory.
The configurable largest-folder list ranks measured projects, worktree repositories, and cache folders.
Click a ranked folder or folder alert to reveal it in the expandable tree.
This is a ranking of tracked candidates, not a whole-disk search.

- Folder rows expand or collapse. Children are sorted by measured size, largest first;
  unmeasured children follow. All rows start collapsed on launch.
- The **refresh arrow (Scan now)** measures existing tracked roots sequentially. A row's refresh button
  measures that folder. the **stop-circle (Stop scan)** discards the unfinished result and keeps completed readings.
- Spinners identify active folders; clocks identify folders waiting in the current batch.
  Previous sizes stay visible until a measurement completes.
- The **folder-plus icon (Add folder)** adds a tracked root. Right-click a row to scan, copy its path, or show
  it in Finder. Added roots also offer **Stop tracking**; this never deletes the folder.
- The info icon explains measurements. The gear opens settings and the alert legend. **Back** discards unsaved edits;
  **Save settings** applies them. **Quit Disk Monitor** is the power icon in the footer.
- Click outside the popup, press Escape, or click its menu bar icon again to close it.

## Refresh and resource use

| Setting | Default | Allowed values | Work performed |
|---|---|---|---|
| Free disk space | 30 seconds | 5–3,600 seconds | Filesystem capacity query; no directory walk |
| Folder sizes | 5 minutes | 1–1,440 minutes | Recursive `du`, one tracked root at a time |

Settings persist across restarts. Existing saved choices take precedence over defaults.
Opening the popup refreshes free space, not folder sizes. Launch scans roots with
missing or old readings. An automatic tick during a scan is skipped; scans do not overlap.
Saving intervals replaces both timers without interrupting an active scan.

Folder scans can take seconds or minutes and create disk I/O; cost depends on file
count and filesystem load. No fixed CPU/memory or duration guarantee has been measured.
Top-five rankings and alerts use cached readings and do not trigger extra scans.

## Alert legend

| Badge | Meaning |
|---|---|
| Red | Less than **10% (configurable)** free |
| Orange ! | Less than **20% (configurable)** free, or folder growth of **10 GiB or more** between comparable scans |
| Yellow ? | Incomplete/failed tracked-root measurement or unavailable free-space reading |
| No badge | No active alerts in the available readings |

Red takes priority over orange, then yellow. Failed free-space queries show yellow ?. At exactly the critical threshold the
space warning is orange; at exactly the warning threshold there is no space warning. Click the
icon for the reasons. These are visual alerts, not macOS notification banners.
Cancellation alone does not raise an alert. Growth changes only after folder scans;
it compares the latest comparable measurements, not a fixed time window.

## What is tracked

Paths are relative to your home directory:

| Row | Path |
|---|---|
| Folders | User-selected paths (existing saved labels are preserved) |
| Library caches | `~/Library/Caches` |
| Go modules | `~/go/pkg/mod` |
| Cargo | `~/.cargo` |
| Rust toolchains | `~/.rustup` |
| Anvil temporary files | `~/.foundry/anvil/tmp` |
| Claude session history | `~/.claude/projects` |
| Nix store | `/nix/store` |
| Docker VM storage | `~/Library/Containers/com.docker.docker/Data/vms` |

Use **Add folders…** to select roots or deep folders needing scheduled measurements.
Nix store is measured at `/nix/store` when present or previously measured. Nix
reclaimable-space estimates and Docker-internal accounting are not implemented.

## Reading sizes correctly

`du -k -d 2` recursively measures a root but reports only two levels beneath it.
Expand further and scan a row for deeper readings. The tree lists directories only;
folder totals also include files. Hidden directories are included; symlink directories
are not expanded. Sizes use binary formatting, although the formatter displays labels
such as GB rather than GiB.

Folders may overlap or share APFS storage. Do not sum rows or treat their sizes as
space guaranteed to be reclaimable. Free space and folder totals are different measurements.
A failed scan keeps an existing complete reading. Without a complete reading, partial
results show **≥** and have no growth comparison. Hover a size to see its measurement time.
Protected folders may be unreadable; permission failures are not zero-byte results.
The app does not request Accessibility or Screen Recording permission.

Readings and added roots live in
`~/Library/Application Support/DiskMonitor/readings.json`; intervals use UserDefaults.
The popup intentionally uses a soft charcoal theme. Its drive icon follows the native
menu bar tint, with a separate colored warning badge.

Known limitations include stale cached paths, limited scan-error persistence, and no
schema migration or backup system. The bundle declares macOS 13, but the build does
not explicitly target it and the UI uses newer APIs. Do not claim macOS 13 support.
See [Architecture](ARCHITECTURE.md) for details.

## Navigation and partial scans

Info and Settings use a compact title header and retain the dashboard footer.
Clicking either icon again returns to the dashboard; switching icons goes directly
to the other page. Back stays fixed above the footer on the right and discards
unsaved settings edits. Quit is the footer’s rightmost power icon.

Path-specific scan errors affect that path, its ancestors, and descendants;
unaffected siblings can still have complete readings. Unrecognized diagnostics
conservatively mark the whole scan partial. A fresh complete measurement repairs
an old partial label without inventing a growth delta. Previously saved partial
flags remain until remeasurement; they are not blindly cleared. Hover
**Partial · scan error** for the cause, or inspect the tracked-root alert.

See [Architecture](ARCHITECTURE.md) for parser behavior, persistence, and known gaps,
and [Development](DEVELOPMENT.md) for missing-icon diagnosis.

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

In Settings, Free disk space and Folder sizes stay together at the top, followed
by their Save settings button. Tracked folders appears below these refresh controls.

Settings → Free-space alerts accepts whole percentages with 1 ≤ red < orange ≤ 100.
Defaults are 10% and 20%. Save alert thresholds applies both immediately and
persists them across restarts; Back discards unsaved threshold edits. The preview
and legend show each percentage’s equivalent storage using the monitored volume.
Upgrading replaces the old fixed 125/300 GiB limits with these percentage defaults.
Folder growth remains an independent 10 GiB threshold.

## Folder labels in Settings

Under Tracked folders, **Folders → Add folders…** accepts source directories,
agent workspaces and other folders. The same Add folders… action is available
on the dashboard. **Caches & tools** remains separate. Existing folder labels,
paths, saved measurements and ranking behavior are unchanged.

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
shown on the folder row and preserves complete saved measurements. EPERM does not
prove Full Disk Access is missing. The row can open System Settings when the user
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

## Folders protected by macOS

Info contains shared guidance for every tracked folder, including custom roots and
caches. Permission-only failures are not empty folders. Full Disk Access can be
reviewed in System Settings → Privacy & Security; reopen Disk Monitor after changing
it and refresh the affected folder. This broad permission does not override every
system ownership restriction. Background approval, Full Disk Access and administrator
authorization are distinct; a helper launch failure must not be described as missing
disk access. Adding a folder does not authorize administrator measurement.

The general guidance does not extend the Spotlight-only administrator operation to
other paths. Future protected-folder support requires separate validation. The scanner never
accepts arbitrary folder paths.

At startup, Disk Monitor checks access for enabled folders even when their saved
sizes are recent. If action is needed, its normal popup opens with permission
buttons in Needs Attention. Full Disk Access still requires your action in System
Settings; the app cannot read or switch that checkbox through a public API. The
Library caches check includes immediate child directories, but cannot guarantee
access to every nested item without scanning it. Background approval is checked
through macOS service status. Updates refresh this app's background registration;
you may need to approve it again. Saved measurements are retained.

## Spotlight exclusion controls

Open **Settings** and expand **Spotlight exclusions**, below Caches & tools. It uses the
same layout: default folders have checkboxes, folders you add have **Remove**, and
**Add folders…** chooses another folder and excludes it. Checked means the folder is
hidden from Spotlight search; Disk Monitor keeps measuring it.

The list comes from the Spotlight scanner, so "Spotlight index" must be checked under
Caches & tools. Reading needs no other permission. Changing a folder needs Accessibility
(**Allow…** appears once): Disk Monitor opens System Settings → Search Privacy behind your
windows, applies the change, confirms it with the scanner, and quits System Settings again
if it had to launch it. Unchecking takes about a second and never takes focus. Checking or
adding a folder brings System Settings to the front for a few seconds, because choosing
the folder needs real keystrokes; keep your hands off until Disk Monitor's Settings
reopens. Hidden folders such as `~/.cargo` work too. Folders on another volume (for example
a separate Nix Store volume) are not offered: each volume keeps its own Spotlight list, and
Disk Monitor reads only the main volume's. Exclude those in System Settings. **Remove** on an added folder includes it in Spotlight again and drops it from
the list. A folder excluded through a parent folder can't be unchecked on its own, and a
removal is refused when two excluded folders share a name; change those in System
Settings. "Unknown" means the state could not be read, not that a folder is included.

## Protected-folder access status

The dashboard keeps a compact status panel below its header, outside the scrolling
folder list. It covers the protected reader, Library caches, and other folders that
have requested access during this app session. Existing grouped permission actions
remain in Needs Attention.

- **Checking folder access…**: the startup or requested access check is still running.
- **Access check passed**: the preflight succeeded; this does not prove a full scan.
- **Connecting to folder reader…**: a measurement was requested, but the reader has
  not yet responded. This is not shown as a healthy scan.
- **Scan in progress**: the privileged reader has connected and received the scan
  request, or an ordinary scan was dispatched. The complete result is still pending.
- **Folder access needs attention**: access or measurement failed, or scanner
  completion is unconfirmed. The reason remains visible even when macOS displays
  enabled permission switches. An unconfirmed operation retains its existing Mac
  restart guidance.

After a folder's first complete successful scan, its status disappears. Routine
checks and later scans remain quiet for that folder; a new failure brings the
warning back. Other folders still waiting for access remain visible. Cancelling
or returning an old saved size does not count as successful access verification.

For a **Spotlight index** connection timeout, choose **Retry scanner** in
**Needs Attention** to check again immediately. **Background settings…** opens
Login Items & Extensions so you can review background access. A timeout alone
cannot identify a missing permission. If macOS reports that a specific approval
is required, use its existing permission card. The previous size stays visible.

Repeated connection failures slow automatic retries to at most one every five
minutes. A response from the scanner restores normal checking.

While permission approval is pending, a lightweight check runs every five seconds, separately
from folder-size scans. Background approval retains its existing one-second status
poll. Checks do not overlap or repeatedly register the scanner, and stop once the
pending access is resolved. A newly readable folder clears its request and resumes
through the normal scan queue, including permissions granted outside the app's
Settings button. Checks pause while the protected reader is busy or completion
is unconfirmed. If access remains blocked despite enabled permission switches,
quit and reopen Disk Monitor as suggested. The app cannot determine the Full Disk
Access checkbox state or guarantee that a restart is necessary. No automatic
restart or permission reset is performed.

![Protected-folder status examples](screenshots/access.png)
