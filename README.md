# Gore for Android — local tester builds

**Gore** is a personal planner for tasks, events, habits, routines and goals. This repository holds the local-only Android test build for our usability round. Anyone with the link can view and download it — no GitHub account is needed.

**[Download the latest tester build](https://github.com/tatendachitima/gore-calendar-android-testers/releases/tag/v0.1.18-testers)**

## Visual preview

The screenshots below are from the 0.1.18 Android build using its built-in sample week. No real planner data is shown.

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
</table>

## Current test build

**Gore Android 0.1.18 — local tester build** (pre-release)

- Download page: https://github.com/tatendachitima/gore-calendar-android-testers/releases/tag/v0.1.18-testers
- APK: `gore-android-0.1.18.apk` (Android 8.0+, versionCode 18, signed release build)
- SHA-256: `21d679a849f4b9ee4a410c2a8d975991cc74d08f88a6f93745e1d84fe600c782`
- Tester guide: `TESTER_GUIDE.md` (attached to the release)
- Checksums: `SHA256SUMS.txt`
- Single download: `gore-android-0.1.18-tester-kit.zip` (APK, guide, release notes, checksums)

Verify the download before installing:

```sh
sha256sum -c SHA256SUMS.txt
```

## What this test is

- **Local only.** No account, sign-in, cloud sync or hub connection. Everything stays on the device.
- **No calendar or task connections yet.** Google Calendar, Microsoft/Outlook, Notion, Google Tasks, Todoist and similar connections are planned after this usability round. The app says so on first launch.
- **What works:** Today, Week and Month views; Capture for tasks and events; Inbox and Someday; Routines; Habits; Goals and milestones; time blocks; home-screen widgets; reminders; backup export/import; automatic on-device recovery copy; first-launch tour.
- **Install:** Android 8.0 or newer. Allow install from the browser or Files app if prompted, and choose **Install anyway** if Play Protect warns about an unknown build.
- **Keep your data safe:** Settings → Data → Export saves a backup. Uninstalling removes local data.

## First launch

Tap **Start using Gore**, then follow the short tour or skip it. Replay it from **Settings → General → Walkthrough → Show again**. Task details open behind **Details**; **Mark complete** closes the task window.

## Feedback

Send short notes, screenshots or a voice message about what felt useful, what was confusing, anything that broke (device, screen, what you tapped), and which connection you want first. Please do not send full backup files or sensitive personal information.

## Notes

- The APK and tester guide contain no personal data, backups, secrets or signing keys. Source code is not published here.
- Testers do not need a GitHub account to download from this public repository.
- To close access at the end of the round, change the repository back to private or remove the release. That does not delete data already on testers' devices.
