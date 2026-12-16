# Disk Monitor

**See where your disk space goes, straight from the macOS menu bar.**

Disk Monitor shows free space, your largest measured folders (five by default), and growth between
scans in a compact native dashboard. Follow projects, worktrees, and shared development
caches without leaving your current app.

<p align="center">
  <img src="docs/screenshots/dashboard.png" alt="Disk Monitor dashboard showing free space and the five largest measured folders" width="440">
</p>

*Current SwiftUI interface rendered with illustrative folder sizes. This is example data, not a live disk reading.*

## Table of contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [Alerts](#alerts)
- [Privacy and measurement limits](#privacy-and-measurement-limits)
- [App updates](#app-updates)
- [Documentation](#documentation)
- [Contributing](#contributing)

## Overview

- **Free space at a glance.** A lightweight capacity check runs separately from folder scans.
- **Find growing folders.** The configurable largest-folder list ranks measured projects and caches; expand the tree to investigate.
- **See scan progress.** Active and queued folders have distinct indicators, with previous sizes kept visible.
- **Choose your cadence.** Configure free-space and folder-scan intervals independently.
- **Know when to look.** Menu bar badges distinguish low space, large growth, and incomplete measurements.

Built with SwiftUI and AppKit. **Version 1.0.0** is the first stable version. CI produces drag-to-Applications DMGs
for macOS 15+, with separate Apple Silicon and Intel downloads. Releases use a dedicated self-signed certificate; source builds without the signer are ad-hoc
signed. Apple notarization and launch-at-login are not configured. Signed in-app updates are available from Settings.

## Installation

Download the DMG for your Mac from [Releases](https://github.com/dohernandez/disk-monitor/releases), quit the previous copy, and drag the app into **Applications**. These builds are not Apple-notarized; see the [release and installation guide](docs/RELEASING.md).

### Build from source

You need a Mac with Apple Command Line Tools (Swift) and Python 3 for the build script.
The deployment target is explicitly macOS 15. CI builds and tests Apple Silicon and
Intel separately; older macOS versions are not supported.

```sh
git clone https://github.com/dohernandez/disk-monitor.git
cd disk-monitor
task build:app
task build:app -- --test
task build:check -- --test-build "build/test/Disk Monitor.app"
task build:check -- "build/Disk Monitor.app"
open "build/Disk Monitor.app"
```

All project tooling runs through [Task](https://taskfile.dev). To contribute, install the pinned
Task if you don't have it (`python3 taskfiles/provision/scripts/install_task.py --dir ~/.local/bin`),
run `task provision:setup-dev` once (pinned lint tool and git hooks), then `task --list`.
`task build:app -- --test` builds a separate test app in `build/test` with the native
self-tests; the release app in `build` contains no test launch modes.

The app lives in `build/Disk Monitor.app`. Run each command only after the preceding
one succeeds. When updating a running copy, follow [safe replacement and recovery](docs/DEVELOPMENT.md).

## Usage

Click the drive icon in the menu bar to open the dashboard. Click a top-five entry to
reveal its folder, or expand folder rows to explore children, largest first.

| Control | Action |
|---|---|
| Folder plus | Add another tracked folder |
| Refresh / stop | Scan tracked folders, or stop the current scan |
| Row refresh | Measure that folder and its next two levels |
| Info | Explain how measurements work |
| Settings | Change refresh intervals and read the alert legend |
| Power | Quit Disk Monitor |

Free space defaults to **every 30 seconds**; folder scans default to **every 5 minutes**.
Saved preferences take precedence. Scans run in the background, one at a time; a
busy automatic tick is skipped. Click outside or press Escape to dismiss the popup.

Default cache folders are included only when present on this Mac (or previously
measured): Library caches, Go modules, Cargo, Rust toolchains, Anvil scratch, Claude
history, Docker VM storage and the Nix store. Use **Settings → Tracked folders → Folders → Add folders…** for source code,
workspaces or other directories. Use **Caches & tools** for cache folders. Right-click any tracked root to **Stop tracking**.
Existing saved Projects measurements remain tracked when upgrading.
See the [usage guide](docs/USAGE.md) for exact paths and scan behavior.

<details>
<summary>View settings and the alert legend</summary>

<p align="center">
  <img src="docs/screenshots/settings.png" alt="Disk Monitor settings with independent refresh intervals and the alert legend" width="440">
</p>

*Current interface with default example settings.*

</details>

## Alerts

| Badge | Meaning |
|---|---|
| 🔴 Red ! | Less than **10% (configurable)** free |
| 🟠 Orange ! | Less than **20% (configurable)** free, or growth of **10 GiB or more** between comparable scans |
| 🟡 Yellow ? | Incomplete or failed tracked-root measurement, or unavailable free-space reading |
| No badge | No active alert in the available readings |

Red takes priority over orange, then yellow. Click the icon to see the reason.
These are visual menu bar alerts, not macOS notification banners.

## Privacy and measurement limits

Measurements run locally and the app never deletes monitored files. Optional update
checks contact GitHub; no measurements or system profile are sent. There is no telemetry. Its own saved measurements stay in
`~/Library/Application Support/DiskMonitor/`.

Folder sizes can overlap or share APFS storage: **do not add them together or treat
them as guaranteed reclaimable space**. The largest-folder list covers tracked candidates, not
the entire disk. Partial results show **≥**; failed scans preserve earlier complete
readings. Protected folders can remain unreadable. Nix reclaimable space and
Docker-internal accounting are not implemented.

## App updates

Open **Settings → App updates** to check manually or enable daily checks and automatic
installation. Automatic options default off and save immediately. The app verifies
Ed25519 signatures on the feed and download before extraction; a checksum alone is
not accepted. Version 1.0.0 needs one manual upgrade to gain this feature. See the
[update and key-management guide](docs/RELEASING.md#signed-in-app-updates).

Cache directories are restricted to the owner (0700), with private cache files at
0600. Existing cache permissions are tightened without resetting saved data.

## Documentation

| Guide | Contents |
|---|---|
| [Usage and measurements](docs/USAGE.md) | Tracked paths, refresh behavior, sizes and partial readings |
| [Architecture](docs/ARCHITECTURE.md) | Source map, lifecycle, scanner, persistence and known gaps |
| [Development and recovery](docs/DEVELOPMENT.md) | Build, tests, safe replacement, backups and missing-icon diagnosis |
| [Acceptance checks](docs/ACCEPTANCE.md) | Behavior and UI checks to preserve |
| [Agent instructions](AGENTS.md) | Rules for agents maintaining the project |
| [Releases and branch rules](docs/RELEASING.md) | Automated versions, installer verification, signing and main protection |
| [Screenshot sources](docs/screenshots/README.md) | Reproduce these previews without reading live measurements |

## Contributing

Read the architecture and maintenance rules before changing behavior. Keep changes
focused, preserve saved settings and measurements, and run the checks relevant to
your change. Use temporary folders for scanner tests. Include the validation results
and updated screenshots for visible UI changes in your pull request.

Companion app: [Token Monitor](https://github.com/dohernandez/token-monitor).

Permission-only scans: confirmed `du` permission denials show “Protected by macOS”
(or “Partial · protected contents” when a lower-bound size is available). They do
not trigger the menu-bar ? badge. Mixed, unknown and other scan failures still warn;
free-space and growth thresholds are unchanged. Classification uses all diagnostics
before display truncation. Legacy partial readings require a fresh scan before
suppressing their warning. No filesystem permissions are changed.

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

Spotlight index is a detected cache with the same tracking toggle, refresh action,
access flow and scan schedule as other folders. Disk Monitor uses native macOS
permission prompts and reports required access in Needs Attention. There are no
scanner setup or repair windows. The working signed privileged measurement remains
internal to the single app; ordinary folders use direct filesystem access.
Saved readings are kept on failures. See [usage details](docs/USAGE.md#shared-folder-access-and-measurement).

## Spotlight exclusion controls

**Settings → Spotlight exclusions** (collapsed by default) works like Caches & tools:
the default folders have checkboxes, folders you add have **Remove**, and **Add folders…**
excludes another folder. Checked means hidden from Spotlight search; sizes are still
measured. The exact list is read by the Spotlight scanner when the section opens, so it
needs "Spotlight index" checked under Caches & tools. Changing a folder needs
Accessibility and briefly opens System Settings → Search Privacy to apply it, because
macOS has no public API for this; Disk Monitor confirms the result before showing it.
See [usage](docs/USAGE.md#spotlight-exclusion-controls) and
[implementation notes](docs/SPOTLIGHT-AUTOMATION.md).

## Visible protected-folder access status

A status panel below the dashboard header stays visible while you scroll. It
distinguishes access checks, connection attempts and scans in progress. Each folder
leaves the panel after its first successful scan; routine scans stay quiet unless
access fails again. Pending file access is rechecked every five seconds. Repeated
scanner connection failures slow automatic retries to conserve resources. Use
**Retry scanner** or **Background settings…** in the Spotlight index alert.
A connection timeout alone does not establish a missing permission.
