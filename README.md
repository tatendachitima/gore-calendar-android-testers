# Gore — tester builds for Android and Linux

**Gore** is a personal planner for tasks, events, habits, routines and goals. This repository holds the public tester downloads for Android and Linux. Anyone with the link can view and download them — no GitHub account is needed.

**[Download the latest Android tester build](https://github.com/tatendachitima/gore-calendar-android-testers/releases/tag/v0.1.26-testers)**  
**[Download the Linux tester build](https://github.com/tatendachitima/gore-calendar-android-testers/releases/tag/v0.3.31-linux-testers)**

## Visual preview

The Android and Linux screenshots below are from the 0.1.26 and 0.3.31 tester builds using their built-in sample week. No real planner data is shown.

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/01-local-welcome.png" width="250" alt="Gore local test welcome screen"><br><sub><b>Welcome</b> — local test, no account</sub></td>
    <td align="center"><img src="docs/screenshots/02-today.png" width="250" alt="Gore Today view with tasks, habits and timeline"><br><sub><b>Today</b> — due tasks, habits and timeline</sub></td>
    <td align="center"><img src="docs/screenshots/03-week.png" width="250" alt="Gore Week view"><br><sub><b>Week</b> — seven days at a glance</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/04-month.png" width="250" alt="Gore Month view"><br><sub><b>Month</b> — calendar overview</sub></td>
    <td align="center"><img src="docs/screenshots/05-task-details.png" width="250" alt="Gore task window with collapsible Details"><br><sub><b>Task details</b> — collapsed behind Details</sub></td>
    <td align="center"><img src="docs/screenshots/06-local-sync.png" width="250" alt="Gore Settings Sync showing local only"><br><sub><b>Local only</b> — connections after testing</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/07-year.png" width="250" alt="Gore Year view with month sections and sample events"><br><sub><b>Year</b> — big events, milestones and goal dates</sub></td>
    <td align="center"><img src="docs/screenshots/08-inbox.png" width="250" alt="Gore Inbox with three fresh undated tasks"><br><sub><b>Inbox</b> — undated tasks only</sub></td>
    <td align="center">&nbsp;</td>
  </tr>
</table>

## Current Android test build

**Gore Android 0.1.26 — local tester build** (pre-release)

- Download page: https://github.com/tatendachitima/gore-calendar-android-testers/releases/tag/v0.1.26-testers
- APK: `gore-android-0.1.26.apk` (Android 8.0+, versionCode 26, signed release build)
- SHA-256: `e6d4670290f805d5f67dabb4619651af4c1e24a2c1427f58937e49b177ac702e`
- Tester guide: `TESTER_GUIDE.md` (attached to the release)
- Checksums: `SHA256SUMS.txt`
- Single download: `gore-android-0.1.26-tester-kit.zip` (APK, guide, release notes, checksums)
- Earlier builds (`v0.1.25-testers`, `v0.1.21-testers`, `v0.1.18-testers`) remain available.

Verify the download before installing:

```sh
sha256sum -c SHA256SUMS.txt
```

### What is new in 0.1.26

- **Year overview, refreshed:** event bars are drawn to scale with how long they last, with a colour tint and a day badge. Tap an event (or hover/focus on a tablet) for its details. On a tablet, drag an event bar's right edge to change its length, with a live preview and Undo.
- **Event colours:** open an event or Add big event and pick Auto, a preset or a custom colour. Your colour overrides the calendar colour and Auto resets it. Read-only sample events can also take a colour override.
- **All-day Capture:** Capture → Event has an **All day event** button that hides Time and Duration and saves a true all-day event. All-day event details can edit their end date too.
- **Calendar choice:** Add big event and event details offer a calendar picker. On local-only Android, Gore local is the available calendar; Google connections come after testing.
- **Also new in 0.1.25:** the Year view, Inbox for undated tasks only, and full-page Settings with search.
- Installing 0.1.26 over 0.1.25, 0.1.21 or 0.1.18 keeps your planner data.

## Linux test build

**Gore Linux 0.3.31** (pre-release) — desktop app plus its own private local hub.

- Download page: https://github.com/tatendachitima/gore-calendar-android-testers/releases/tag/v0.3.31-linux-testers
- Combined package (recommended): `gore-planner_0.3.31_all.deb` — app + local hub setup on `http://127.0.0.1:8787`
- Portable app: `gore-planner-0.3.31-linux.tar.gz`
- Tester guide: `LINUX_TESTER_GUIDE.md` (attached to the release)
- Checksums: `SHA256SUMS.txt`
- Single download: `gore-linux-0.3.31-tester-kit.zip`

Quick start on Ubuntu 24.04 / a Debian-like desktop:

```sh
sudo apt install ./gore-planner_0.3.31_all.deb
gore-planner
```

The fresh `.deb` setup runs as your normal desktop user, creates a private hub database, keys, vault copy (`~/GoreVaultCopy`) and device token, and leaves any existing hub setup untouched. First setup needs internet once for the hub's Python packages. See `LINUX_TESTER_GUIDE.md` for portable install, Google OAuth (your own client, read-only by default) and optional Tailscale.

### What is new in 0.3.31

- **Year overview, refreshed:** proportional duration bars, colour tint and day badges; hover/focus detail card; drag the right edge of editable event bars (all-day, multi-day, timed) with live preview and Undo. Read-only Google/ICS events, milestones and goal dates are not draggable.
- **Google colours adopted, your colour wins:** Google calendar colours and Google event colours are used automatically; a colour chosen in Event details or Add big event overrides them and survives refresh; Auto resets it. Read-only events can take a local colour override.
- **Calendar connection for big events:** choose a calendar in Add big event or connect a local event in Event details. Google writes remain off by default, so a Google-connected event is stored locally against that calendar until writes are enabled.
- **Capture → All day event:** a button in the Capture event form creates a true all-day event and hides Time/Duration; all-day event details can edit start and end dates.

### Linux preview

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/linux-today.png" width="380" alt="Gore Linux Today view"><br><sub><b>Today</b> — tasks, habits and timeline</sub></td>
    <td align="center"><img src="docs/screenshots/linux-year.png" width="380" alt="Gore Linux Year view with hover details"><br><sub><b>Year</b> — hover details and drag-to-resize bars</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/linux-event-details.png" width="380" alt="Gore Linux event details with calendar and colour picker"><br><sub><b>Event details</b> — calendar and colour</sub></td>
    <td align="center"><img src="docs/screenshots/linux-capture-allday.png" width="380" alt="Gore Linux Capture with All day event selected"><br><sub><b>Capture</b> — All day event</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/linux-inbox.png" width="380" alt="Gore Linux Inbox with undated tasks"><br><sub><b>Inbox</b> — undated tasks only</sub></td>
    <td align="center">&nbsp;</td>
  </tr>
</table>

## What this test is

- **Android test build is local only.** No account, sign-in, cloud sync or hub connection on fresh Android installs. Everything stays on the device.
- **Linux test build includes a private local hub.** No account or remote server; the hub runs on your computer at `127.0.0.1:8787`. Google Calendar is optional and read-only if you set it up with your own OAuth client.
- **Not built yet:** Microsoft/Outlook, Notion, Google Tasks, Todoist and similar connections. On Android, Google Calendar and the other connections are planned after this usability round.
- **What works:** Today, Week, Month and Year views; Capture for tasks, timed events and all-day events; event colours; Inbox (undated tasks only) and Someday; Routines; Habits; Goals and milestones; time blocks; home-screen widgets (Android); reminders; backup export/import; first-launch tour.
- **Android install:** Android 8.0 or newer. Allow install from the browser or Files app if prompted, and choose **Install anyway** if Play Protect warns about an unknown build.
- **Keep your data safe:** Settings → Data → Export saves a backup. Uninstalling the Android app removes local data; on Linux, hub data and the vault copy stay under your home folder unless you remove them.

## First launch

On Android, tap **Start using Gore**, then follow the short tour or skip it. On Linux, follow or skip the desktop tour. Replay the tour from **Settings → General → Walkthrough → Show again**. Task details open behind **Details**; **Mark complete** closes the task window.

## Feedback

Send short notes, screenshots or a voice message about what felt useful, what was confusing, anything that broke (device, screen, what you tapped), and which connection you want first. Please do not send full backup files or sensitive personal information.

## Notes

- The APK, Linux packages and tester guides contain no personal data, backups, secrets or signing keys. Source code is not published here.
- Testers do not need a GitHub account to download from this public repository.
- To close access at the end of the round, change the repository back to private or remove the release. That does not delete data already on testers' devices.
