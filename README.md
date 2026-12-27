# Gore — tester builds for Android and Linux

**Gore** is a personal planner for tasks, events, habits, routines and goals. This repository holds the public tester downloads for Android and Linux. Anyone with the link can view and download them — no GitHub account is needed.

**[Download the latest Android tester build](https://github.com/tatendachitima/gore-calendar-android-testers/releases/tag/v0.1.27-testers)**  
**[Download the Linux tester build](https://github.com/tatendachitima/gore-calendar-android-testers/releases/tag/v0.3.32-linux-testers)**

## Visual preview

The Android and Linux screenshots below are from the 0.1.27 and 0.3.32 tester builds using their built-in sample week. No real planner data is shown.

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
    <td align="center"><img src="docs/screenshots/09-repeat.png" width="250" alt="Add big event with a yearly repeat and interval"><br><sub><b>Repeat</b> — yearly, or every N</sub></td>
  </tr>
</table>

## Current Android test build

**Gore Android 0.1.27 — local tester build** (pre-release)

- Download page: https://github.com/tatendachitima/gore-calendar-android-testers/releases/tag/v0.1.27-testers
- APK: `gore-android-0.1.27.apk` (Android 8.0+, versionCode 27, signed release build)
- SHA-256: `070952f57d81120fad37698aa59cd2f82024b008b18fe32744ab06dbeea79365`
- Tester guide: `TESTER_GUIDE.md` (attached to the release)
- Checksums: `SHA256SUMS.txt`
- Single download: `gore-android-0.1.27-tester-kit.zip` (APK, guide, release notes, checksums)
- Earlier builds (`v0.1.26-testers`, `v0.1.25-testers`, `v0.1.21-testers`, `v0.1.18-testers`) remain available.

Verify the download before installing:

```sh
sha256sum -c SHA256SUMS.txt
```

### What is new in 0.1.27

- **Repeat big events:** Add big event and Event details now have a **Repeat** field — Does not repeat, Daily, Every weekday (Mon–Fri), Weekly, Monthly or Yearly — plus an **Every N** interval (1–99) and a live summary such as "Every year on 7 August".
- **Every occurrence, everywhere:** a repeating event appears on its dates in Year, Month, Week and Today, with a repeat mark on Year bars, a "Repeats …" line in the hover/details card, and reminders over the next seven days.
- **Series edits:** saving Event details changes the whole series with Undo. Recurring Year bars have no drag handle so one occurrence cannot accidentally change the series; change the length in Event details instead.
- **Also included from 0.1.26:** proportional Year bars with hover details and drag-to-resize, event colour picker (Auto/preset/custom), calendar picker for big events, Capture → **All day event**, and the 0.1.25 Year view, undated-only Inbox and full-page Settings.
- **Limits:** repeats are open-ended for now (no "ends on" or "after N times" picker) and there is no "this occurrence only" edit yet. On this local-only build Google connections come after testing.
- Installing 0.1.27 over 0.1.26, 0.1.25, 0.1.21 or 0.1.18 keeps your planner data.

## Linux test build

**Gore Linux 0.3.32** (pre-release) — desktop app plus its own private local hub.

- Download page: https://github.com/tatendachitima/gore-calendar-android-testers/releases/tag/v0.3.32-linux-testers
- Combined package (recommended): `gore-planner_0.3.32_all.deb` — app + local hub setup on `http://127.0.0.1:8787`
- Portable app: `gore-planner-0.3.32-linux.tar.gz`
- Tester guide: `LINUX_TESTER_GUIDE.md` (attached to the release)
- Checksums: `SHA256SUMS.txt`
- Single download: `gore-linux-0.3.32-tester-kit.zip`

Quick start on Ubuntu 24.04 / a Debian-like desktop:

```sh
sudo apt install ./gore-planner_0.3.32_all.deb
gore-planner
```

The fresh `.deb` setup runs as your normal desktop user, creates a private hub database, keys, vault copy (`~/GoreVaultCopy`) and device token, and leaves any existing hub setup untouched. First setup needs internet once for the hub's Python packages. See `LINUX_TESTER_GUIDE.md` for portable install, Google OAuth (your own client, read-only by default) and optional Tailscale.

### What is new in 0.3.32

- **Repeat big events:** Add big event and Event details now have a **Repeat** field — Does not repeat, Daily, Every weekday (Mon–Fri), Weekly, Monthly or Yearly — plus an **Every N** interval (1–99) and a live summary such as "Every year on 7 August".
- **Every occurrence, everywhere:** each occurrence appears in Year, Month, Week and Today on its own date, with a repeat mark and "Repeats …" line in the Year hover card; reminders cover repeating timed events over the next seven days. Recurring Year bars have no drag handle so one occurrence cannot accidentally change the series; edit the series in Event details (Undo included).
- **Google-connected events:** set a repeat on an event connected to a Google calendar and it is saved with the event. Google writes remain **off by default**, so the rule is stored locally against that calendar until writes are enabled. When enabled, Gore sends the RRULE to Google and clears it when the repeat is removed. Google pull keeps recurring events as one master series instead of separate instances; rules Gore cannot render stay read-only with a note.
- **Also included from 0.3.31:** proportional Year duration bars, hover/focus detail card, drag-to-resize on non-repeating bars, Google calendar/event colours with your local override winning, calendar picker for big events, Capture → **All day event**, and the 0.3.30 Year view, undated-only Inbox and full-page Settings.
- **Limits:** repeats are open-ended (no "ends on" or "after N times" picker) and there is no "this occurrence only" edit yet; changes apply to the series. Google-connected repeating events need Google writes enabled before the rule reaches Google.

### Linux preview

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/linux-today.png" width="380" alt="Gore Linux Today view"><br><sub><b>Today</b> — tasks, habits and timeline</sub></td>
    <td align="center"><img src="docs/screenshots/linux-year.png" width="380" alt="Gore Linux Year view with hover details"><br><sub><b>Year</b> — hover details and drag-to-resize bars</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/linux-event-details.png" width="380" alt="Gore Linux event details with calendar, Repeat and colour options"><br><sub><b>Event details</b> — repeat, calendar and colour</sub></td>
    <td align="center"><img src="docs/screenshots/linux-repeat.png" width="380" alt="Gore Linux Add big event with a yearly repeat and interval"><br><sub><b>Repeat</b> — yearly, or every N</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/linux-capture-allday.png" width="380" alt="Gore Linux Capture with All day event selected"><br><sub><b>Capture</b> — All day event</sub></td>
    <td align="center"><img src="docs/screenshots/linux-inbox.png" width="380" alt="Gore Linux Inbox with undated tasks"><br><sub><b>Inbox</b> — undated tasks only</sub></td>
  </tr>
</table>

## What this test is

- **Android test build is local only.** No account, sign-in, cloud sync or hub connection on fresh Android installs. Everything stays on the device.
- **Linux test build includes a private local hub.** No account or remote server; the hub runs on your computer at `127.0.0.1:8787`. Google Calendar is optional and read-only if you set it up with your own OAuth client.
- **Not built yet:** Microsoft/Outlook, Notion, Google Tasks, Todoist and similar connections. On Android, Google Calendar and the other connections are planned after this usability round.
- **What works:** Today, Week, Month and Year views; Capture for tasks, timed events and all-day events; recurring events; event colours; Inbox (undated tasks only) and Someday; Routines; Habits; Goals and milestones; time blocks; home-screen widgets (Android); reminders; backup export/import; first-launch tour.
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
