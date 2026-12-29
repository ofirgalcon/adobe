# Adobe Creative Cloud Module for MunkiReport

Reporting for Adobe Creative Cloud applications: inventory, year edition, and optional update-status against Adobe’s update channel.

## Requirements

### Required

- **Adobe Uninstaller** at `/usr/local/bin/AdobeUninstaller`

Without AdobeUninstaller the client script exits and reports nothing. Installed apps, versions, and year editions come from `AdobeUninstaller --list`; RUM can also add rows for apps RUM knows about that are not in the uninstaller list (with no installed version).

### Optional — Remote Update Manager (RUM)

- **Adobe Remote Update Manager** at `/usr/local/bin/RemoteUpdateManager`

**You do not need RUM installed** to use this module. Many sites never deploy it (e.g. Adobe via Munki, or staff who manage their own versions). With only AdobeUninstaller you still get installed apps, versions, and year editions.

Deploy RUM only if you want **update status** (installed vs Adobe’s latest) for Creative Cloud apps. Without RUM (or until a RUM list succeeds), latest-version and Yes/No stay **Unknown**. Creative Cloud Desktop (`KCCC`) can still resolve latest via helpx.adobe.com without RUM.

| What you want | AdobeUninstaller | RUM |
|---|---|---|
| Inventory + year editions | Required | Not needed |
| Up-to-date / update-available status | Required | Required |
| Creative Cloud Desktop (KCCC) latest version | Required | Not needed (uses helpx.adobe.com) |

This module never installs or applies Adobe updates. If RUM is present it only runs `RemoteUpdateManager --action=list` to read latest versions.

### Downloads

- [Adobe Uninstaller](https://helpx.adobe.com/uk/creative-cloud/help/uninstall-creative-cloud-desktop-app.html)
- [Adobe Remote Update Manager](https://adminconsole.adobe.com/) → Packages (optional; Enterprise)

*AdobeUninstaller and RUM typically need an Adobe Enterprise / Admin Console entitlement.*

## Features

- **Application Inventory**: AdobeUninstaller list, plus any RUM-only entries RUM reports
- **Version Tracking**: Current vs latest version comparison (needs RUM, except CCD via helpx). After a trusted RUM list, installed apps RUM does not list are reported current — that means "no update offered" for that app, not a guarantee it is on the newest Adobe release. A partial RUM list can still supply latest versions for the apps it does list.
- **Update Status**: Color-coded indicators (green=up-to-date, red=update needed, grey=unknown)
- **Year Edition Detection**: Automatic mapping to CC 2025, CC 2024, etc.
- **Smart Sorting**: Year editions sorted chronologically (newest first)
- **Efficient Caching**: Installed versions are read locally on every check-in. Adobe servers are contacted only after a successful contact is 6 hours old (`ADOBE_REMOTE_HOURS` in `scripts/adobe`). A failed contact is retried on the next check-in.

## Mapping Configuration

- Year-edition mappings are stored in `adobe_year_edition_map.yml`
- The module requires this YAML file for year-edition resolution (no hardcoded fallback)

## Data Collection

The client script is installed in MunkiReport preflight. It runs on each check-in. It does not have its own schedule.

Every check-in runs `AdobeUninstaller --list` on the Mac and rewrites `preflight.d/cache/adobe.plist`. If that command fails or prints nothing, the previous report is left in place. A successful list with no apps clears the uninstaller inventory, but RUM-only rows can still appear in the report, so the result is not necessarily empty.

If RUM is installed, Adobe is contacted only when the last successful contact is missing or older than 6 hours. That time is stored in `preflight.d/cache/adobe_remote.plist` and is written only after a success:

- `RemoteUpdateManager --action=list` asks Adobe's update service for the latest versions. The collector treats RUM's printed `RemoteUpdateManager exiting with Return Code (0)` line as success — not the process exit status. Partial results (for example Return Code 2) can still supply latest versions for the apps they list.
- Creative Cloud Desktop (`KCCC`) looks up the current installer version on helpx.adobe.com (does not need RUM).
- Camera Raw (`ACR`) is usually omitted by `AdobeUninstaller --list`. Installed version is read from the shared plugin Info.plist under `/Library/Application Support/Adobe/Plug-Ins/…/Camera Raw.plugin` (build suffixes like `(2795)` / `f2795` are stripped for comparison), then merged with RUM like other apps. RUM’s product list and Return Code are read from stdout+stderr (RUM 3.x puts them on stderr).

If either contact fails, its success time is left unchanged, so the next check-in tries again. The last good latest versions are kept until a new contact succeeds. Without RUM, inventory still uploads; only latest-version / update-status stay empty.

## Table Schema

- **app_name** - Application name (e.g., "Adobe Photoshop")
- **sapcode** - Adobe's internal code (e.g., "PHSP")
- **base_version** - Base version number (e.g., "25.0")
- **year_edition** - Creative Cloud year (e.g., "CC 2025")
- **installed_version** - Currently installed version
- **latest_version** - Latest available version
- **description** - Application description from RUM (empty for apps that only appear in the uninstaller list)
- **is_up_to_date** - Update status (1=current, 0=outdated, NULL=unknown)

## User Interface

### Client Tab
Detailed table showing all Adobe applications with version comparison and color-coded update status:
- 🟢 **Green "Yes"** - Current, or no update offered by RUM for this app (see Version Tracking)
- 🔴 **Red "No"** - Update available
- ⚪ **Grey "Unknown"** - Cannot determine (common when RUM is not installed, or no successful RUM list yet)

### Widgets
- **App Names**: Distribution of installed applications
- **Year Editions**: Creative Cloud years (sorted newest first)
- **Update Status**: Overview of apps needing updates
- **SAP Codes**: Distribution of Adobe application codes

### Listings
Complete listing view with sortable columns for fleet management.

## Installation

1. Install the module on the server as `ofirgalcon/adobe` into `local/modules/adobe` (or via Composer, copy/link it into `local/modules/adobe` or add its vendor path to `MODULE_SEARCH_PATHS` — stock MunkiReport 5 does not scan `vendor/ofirgalcon` by default). Add `adobe` to `MODULES` in `.env` and run `php please migrate`.
2. Deploy **AdobeUninstaller** to client machines at `/usr/local/bin/AdobeUninstaller` (required). Deploy **RUM** to `/usr/local/bin/RemoteUpdateManager` only if you want update-status reporting.
3. Rebuild/reinstall the MunkiReport client package so Macs download the preflight script (`scripts/install.sh` registers it). Server deploy alone does not update existing Macs. Collection starts on the next check-in after that.
4. Verify on a Mac: after check-in the Adobe tab shows inventory; Yes/No stays Unknown until a RUM list succeeds (except Creative Cloud Desktop via helpx).

## Data Management

New client check-ins automatically calculate and store correct year editions.

## Troubleshooting

- **No data**: Verify AdobeUninstaller is at `/usr/local/bin/AdobeUninstaller` and that `AdobeUninstaller --list` works on the Mac
- **Everything Unknown / no latest versions**: Expected without RUM, or when RUM has never succeeded; install RUM or fix its network/Adobe contact if you want Yes/No status
- **Yes on apps that look old**: after a trusted RUM list, apps RUM does not list are reported current ("no update offered"), which is not a guarantee they are on the newest Adobe release.
- **RUM ran but status stays Unknown**: check RUM output ends with `RemoteUpdateManager exiting with Return Code (0)`; the collector uses that printed line, not the process exit status.
