# Gore — tester builds for Android and Linux

**Gore** is a personal planner for tasks, events, habits, routines and goals. This repository holds the public tester downloads for Android and Linux. Anyone with the link can view and download them — no GitHub account is needed.

**[Download the latest Android tester build](https://github.com/tatendachitima/gore-calendar-android-testers/releases/tag/v0.1.29-testers)**  
**[Download the Linux tester build](https://github.com/tatendachitima/gore-calendar-android-testers/releases/tag/v0.3.34-linux-testers)**

## Visual preview

The Android and Linux screenshots below are from the 0.1.29 and 0.3.34 tester builds using their built-in sample week plus demo birthday entries. No real planner data is shown.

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
  <tr>
    <td align="center"><img src="docs/screenshots/10-month-tray.png" width="250" alt="Gore Month view with a No day yet tray showing a parked task and event"><br><sub><b>No day yet</b> — parked in a month</sub></td>
    <td align="center"><img src="docs/screenshots/11-month-only-task.png" width="250" alt="Task details with month-only and Set date controls"><br><sub><b>Month only</b> — give it a date later</sub></td>
    <td align="center"><img src="docs/screenshots/12-birthday-today.png" width="250" alt="Gore Today view with the collapsible Birthday card showing a celebration and upcoming birthday"><br><sub><b>Birthdays</b> — celebrate today and count down</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/13-birthday-capture.png" width="250" alt="Gore Capture with the Birthday template, date and optional birth year"><br><sub><b>Birthday template</b> — name, date, optional year</sub></td>
    <td></td>
    <td></td>
  </tr>
</table>

## Current Android test build

**Gore Android 0.1.29 — local tester build** (pre-release)

- Download page: https://github.com/tatendachitima/gore-calendar-android-testers/releases/tag/v0.1.29-testers
- APK: `gore-android-0.1.29.apk` (Android 8.0+, versionCode 29, signed release build)
- SHA-256: `a63052f63ffe706fbb5e0cff5c9cecc20bc0509aeb769759bc1786fb31a74c3b`
- Tester guide: `TESTER_GUIDE.md` (attached to the release)
- Checksums: `SHA256SUMS.txt`
- Single download: `gore-android-0.1.29-tester-kit.zip` (APK, guide, release notes, checksums)
- Earlier builds (`v0.1.28-testers`, `v0.1.27-testers`, `v0.1.26-testers`, `v0.1.25-testers`, `v0.1.21-testers`, `v0.1.18-testers`) remain available.

Verify the download before installing:

```sh
sha256sum -c SHA256SUMS.txt
```

### What is new in 0.1.29

- **Birthday template in Capture:** choose the **Birthday** chip under Template. Gore switches to Event, all day, repeats every year, stays in Gore and hides Time, Duration and Calendar controls. Add a name, birthday date and optional birth year; the live preview reads like “every year on 15 March · turns 64 · stays in Gore”, and the button becomes **Add birthday**.
- **Fun collapsible Birthday cards in every view:** Today shows a celebratory row for today's birthday (“Happy birthday, Mum!” / “Turns 64 today”) and upcoming birthdays with countdowns. Week has **Birthdays this week**, Month has **Birthdays · December 2026**, and Year has **Birthdays in 2026**. Each card folds open or closed, remembers the choice, and adds cake and rose/gold accents to pills, day lines and Year bars. Birthday pills are not draggable.
- **Year → Add big event Birthday template:** tick **Birthday template** to replace Ends, Repeat and Calendar with one Birthday date and optional birth year. It is mutually exclusive with month-only parking and saves locally with Undo.
- **Birthday Event details:** dedicated editor for date and optional birth year, a static **Gore · Local** calendar, and no Repeat/Park controls. Delete with **Remove event** and Undo.
- **Also included from 0.1.28:** drag scheduling for tasks and events with mouse/pen; month-only parking with Month's **No day yet** tray and **Set date**; refreshed paper/ink date, time and month pickers; repeats, event colours, Year bars, undated-only Inbox and full-page Settings.
- **Limits:** birthdays are local all-day events with a fixed yearly repeat and are not sent to Google. Birth year is optional and only used for “turns N”; there is no contacts list, custom repeat rule, per-occurrence edit or special reminder. A 29 February birthday appears on 28 February in the Birthday cards in non-leap years. Drag needs a mouse or pen; finger dragging is not enabled, so touch users use month-only, **Set date** and the task time-block controls. Read-only, recurring and Google-linked events cannot be parked month-only; multi-day all-day events do not convert to timed by dragging. Repeats are open-ended for now (no "ends on" or "after N times" picker) and editing a repeat changes the whole series. On this local-only build Google connections come after testing.
- Installing 0.1.29 over 0.1.28, 0.1.27, 0.1.26, 0.1.25, 0.1.21 or 0.1.18 keeps your planner data.

## Linux test build

**Gore Linux 0.3.34** (pre-release) — desktop app plus its own private local hub.

- Download page: https://github.com/tatendachitima/gore-calendar-android-testers/releases/tag/v0.3.34-linux-testers
- Combined package (recommended): `gore-planner_0.3.34_all.deb` — app + local hub setup on `http://127.0.0.1:8787`
- Portable app: `gore-planner-0.3.34-linux.tar.gz`
- Tester guide: `LINUX_TESTER_GUIDE.md` (attached to the release)
- Checksums: `SHA256SUMS.txt`
- Single download: `gore-linux-0.3.34-tester-kit.zip`
- Earlier Linux builds (`v0.3.33-linux-testers`, `v0.3.32-linux-testers`, `v0.3.31-linux-testers`, `v0.3.30-linux-testers`) remain available.

Quick start on Ubuntu 24.04 / a Debian-like desktop:

```sh
sudo apt install ./gore-planner_0.3.34_all.deb
gore-planner
```

The fresh `.deb` setup runs as your normal desktop user, creates a private hub database, keys, vault copy (`~/GoreVaultCopy`) and device token, and leaves any existing hub setup untouched. First setup needs internet once for the hub's Python packages. See `LINUX_TESTER_GUIDE.md` for portable install, optional Google Calendar setup and known limits.

### What is new in 0.3.34

- **Birthday template in Capture:** choose the **Birthday** chip to switch to a local all-day event that repeats every year. Add a name, birthday date and optional birth year; the live preview reads like “every year on 15 March · turns 64 · stays in Gore”, and the button becomes **Add birthday**.
- **Collapsible Birthday cards in every view:** Today shows a celebratory row for today's birthday and upcoming birthdays with countdowns; Week, Month and Year get their own fold-away Birthday card with a saved open/closed choice. Month day lines, Week pills and Year bars get cake and rose/gold accents; the Year hover card includes the age.
- **Year → Add big event Birthday template:** tick **Birthday template** to hide Ends, Repeat and Calendar and show one Birthday date and optional birth year. It is mutually exclusive with month-only parking and saves locally with Undo.
- **Birthday Event details:** dedicated editor for date and optional birth year with a static **Gore · Local** calendar and no Repeat/Park controls. Remove with **Remove event** and Undo.
- **Also included from 0.3.33:** drag scheduling (due-task cards to Today timeline, month-only parking, Month tray and **Set date**), refreshed paper/ink date, time and month pickers, repeats, event colours, Year bars, undated-only Inbox and full-page Settings.
- **Limits:** birthdays are local Gore all-day events with a fixed yearly repeat and are not sent to Google or other providers. Birth year is optional and only used to show “turns N”; there is no contacts list, custom repeat rule or per-occurrence edit. A 29 February birthday appears on 28 February in the Birthday cards in non-leap years. Birthday bars on Year cannot be dragged. Drag scheduling uses a mouse or pen (not touch). Google writes remain off by default, so a repeat on a Google-connected event is stored locally until writes are enabled. Repeats are open-ended for now (no "ends on" or "after N times" picker) and changes apply to the whole series; unsupported Google rules stay read-only.

### Linux preview

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/linux-today.png" width="380" alt="Gore Linux Today view"><br><sub><b>Today</b> — tasks, habits and timeline</sub></td>
    <td align="center"><img src="docs/screenshots/linux-birthdays-month.png" width="380" alt="Gore Linux Month view with the collapsible Birthdays card and cake day lines"><br><sub><b>Birthdays in Month</b> — fold-away card and cake lines</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/linux-birthdays-year.png" width="380" alt="Gore Linux Year view with the Birthdays card and cake birthday bars"><br><sub><b>Birthdays in Year</b> — a collapsible card and cake bars</sub></td>
    <td align="center"><img src="docs/screenshots/linux-birthdays-details.png" width="380" alt="Gore Linux birthday Event details with date, optional birth year and static local calendar"><br><sub><b>Birthday details</b> — date, optional birth year, stays local</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/linux-birthdays-add.png" width="380" alt="Gore Linux Add big event with the Birthday template checked"><br><sub><b>Birthday template</b> — Add big event</sub></td>
    <td align="center"><img src="docs/screenshots/linux-event-details.png" width="380" alt="Gore Linux event details with date, time, calendar, Repeat, Park in month and colour options"><br><sub><b>Event details</b> — pickers, repeat, park in month and colour</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/linux-year.png" width="380" alt="Gore Linux Year view with hover details"><br><sub><b>Year</b> — hover details and drag-to-resize bars</sub></td>
    <td align="center"><img src="docs/screenshots/linux-repeat.png" width="380" alt="Gore Linux Add big event with a yearly repeat and interval"><br><sub><b>Repeat</b> — yearly, or every N</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/linux-capture-allday.png" width="380" alt="Gore Linux Capture with All day event selected"><br><sub><b>Capture</b> — All day event</sub></td>
    <td align="center"><img src="docs/screenshots/linux-month-tray.png" width="380" alt="Gore Linux Month view with a No day yet tray"><br><sub><b>No day yet</b> — parked items wait above the calendar</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/linux-inbox.png" width="380" alt="Gore Linux Inbox with undated tasks"><br><sub><b>Inbox</b> — undated tasks only</sub></td>
    <td></td>
  </tr>
</table>

## What this test is

- **Android test build is local only.** No account, sign-in, cloud sync or hub connection on fresh Android installs. Everything stays on the device.
- **Linux test build includes a private local hub.** No account or remote server; the hub runs on your computer at `127.0.0.1:8787`. Google Calendar is optional and read-only if you set it up with your own OAuth client.
- **Not built yet:** Microsoft/Outlook, Notion, Google Tasks, Todoist and similar connections. On Android, Google Calendar and the other connections are planned after this usability round.
- **What works:** Today, Week, Month and Year views; Capture for tasks, timed events, all-day events and birthdays; collapsible Birthday cards; recurring events; drag scheduling with mouse/pen; month-only parking for tasks and local events; restyled date/time/month pickers; event colours; Inbox (undated tasks only) and Someday; Routines; Habits; Goals and milestones; time blocks; home-screen widgets (Android); reminders; backup export/import; first-launch tour.
- **Android install:** Android 8.0 or newer. Allow install from the browser or Files app if prompted, and choose **Install anyway** if Play Protect warns about an unknown build.
- **Keep your data safe:** Settings → Data → Export saves a backup. Uninstalling the Android app removes local data; on Linux, hub data and the vault copy stay under your home folder unless you remove them.

## First launch

On Android, tap **Start using Gore**, then follow the short tour or skip it. On Linux, follow or skip the desktop tour. Replay the tour from **Settings → General → Walkthrough → Show again**. Task details open behind **Details**; **Mark complete** closes the task window.

## Feedback

Send short notes, screenshots or a voice message about what felt useful, what was confusing, anything that broke (device, screen, what you tapped), how birthdays felt across Today/Week/Month/Year, how drag scheduling, month-only parking and the refreshed date/time pickers felt, and which connection you want first. Please do not send full backup files or sensitive personal information.

## Notes

- The APK, Linux packages and tester guides contain no personal data, backups, secrets or signing keys. Source code is not published here.
- Testers do not need a GitHub account to download from this public repository.
- To close access at the end of the round, change the repository back to private or remove the release. That does not delete data already on testers' devices.
