# Gore for Android — local tester builds

This private repository holds local-only test builds of **Gore**, a personal planner for tasks, events, habits, routines and goals. Access is limited to named testers invited as collaborators.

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

## For the owner

- Testers need a GitHub account and a collaborator invite with **Read** access to this repository; a private release is not visible to anyone else.
- To add a tester: **Settings → Collaborators → Add people** in this repository.
- The APK and tester guide contain no personal data, backups, secrets or signing keys. Source code is not published here.
- At the end of the round, remove collaborators or the release to close access. That does not delete data already on testers' devices.
