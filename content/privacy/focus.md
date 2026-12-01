---
title: "Focus privacy"
app: "Focus"
tool: "/outils/focus"
description: "What Focus stores on your device, which servers it connects to, and how to delete its data."
summary: "Your focus history on the device; optionally your own Interstice server and your calendars."
lede: "Focus records focused work on your device. It connects only to an Interstice server you set up and reads the calendars you choose, and it has no analytics or tracking."
checked: 2026-12-01
---

## On your device

- Categories, weekly targets, templates and your session history are stored in
  the app's local database: SwiftData on iOS, Room on Android, SQLite on
  desktop. The running timer's state is kept in app preferences. The app does
  not encrypt session history or task titles itself.
- If you connect Interstice, a cache of your tasks and day plan and a record of
  the focus time already sent are kept in protected app storage, excluded from
  iOS and Android backups.
- Reminders before appointments and at the end of a focus block are local
  notifications scheduled on the device.
- On iPhone and iPad, App Lock (off unless you turn it on) uses Face ID,
  Touch ID or your passcode through iOS. Focus only learns whether unlocking
  succeeded.

## Passwords and tokens

- The Interstice address and device access key are stored in the Keychain:
  on iOS readable only on this device after it has been unlocked once since
  starting, and in the macOS Keychain for the desktop preview. Android
  encrypts them with a key in the Android Keystore. On Linux and Windows they
  stay in memory until the app closes.
- Calendar passwords for CalDAV (Android and desktop) are stored in the same
  way.

## Network connections

Focus works without a network. It connects only to what you set up:

- **Your Interstice server**, at the HTTPS address you enter with a device
  access key. Focus loads your tasks and day plan from it, and sends the focus
  minutes you complete on a task, task completions (always after you confirm),
  task details you edit, tasks you create, your planning preferences and the
  text you type when you ask it to propose a task.
- **Your calendars.** On iOS, with your permission, Focus reads appointments
  from the calendars you select in the system Calendar; accounts there are
  synchronised by iOS. On Android and desktop, it reads the CalDAV calendar
  addresses you enter. Focus never creates or changes calendar entries.
- **FlowSavvy (Android and desktop only).** The iPhone app has no FlowSavvy
  connection. On Android and desktop, Focus offers an optional FlowSavvy
  connection; only after you add a FlowSavvy API key does it send focus
  minutes and task completions to FlowSavvy.
- Links in Settings → About open in your browser only when you tap them.

## No analytics or tracking

Focus contains no analytics, advertising, crash-reporting or tracking code, and
needs no Établi account.

## Deleting your data

- **Disconnect** in the Interstice settings removes the access key.
- To stop calendar access on iOS, turn it off in the Settings app under
  Privacy & Security → Calendars.
- **Delete** removes a category you no longer need.
- Deleting the app removes your history, settings and caches. iOS can keep
  Keychain items after an app is deleted, so disconnect first if you want the
  access key removed as well.
- Tasks and recorded time on your Interstice server are not affected.
