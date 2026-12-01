---
title: "Courrier privacy"
app: "Courrier"
tool: "/outils/courrier"
description: "What Courrier stores on your device, which servers it connects to, and how to delete its data."
summary: "Your mail server and Nextcloud, the feeds you add, and mail setup lookups for your domain."
lede: "Courrier keeps a local copy of your mail, calendars, contacts, tasks, notes and feeds. It connects to the servers and feeds you add, keeps passwords in secure storage, and has no analytics or tracking."
checked: 2026-12-01
---

## On your device

- Mail (the latest 100 messages per folder, and the bodies you open),
  calendars, contacts, tasks, notes and feed articles are stored in a local
  database so that they stay readable offline. The app does not encrypt this
  database. On Android it is excluded from automatic backup and device
  transfer.
- Settings are stored as app preferences. A settings export contains only
  non-sensitive preferences: no credentials and no content.
- Reminders for events and task deadlines are local notifications scheduled on
  the device.
- App Lock and the lock on individual notes (off unless you turn them on) use
  the device's own authentication, such as Face ID, Touch ID or your passcode.
  Courrier only learns whether unlocking succeeded. A note lock controls access
  in the app; it does not encrypt the note.

## Passwords and tokens

- Mail and Nextcloud passwords are kept in the platform's secure storage: the
  Keychain on iOS and macOS, storage protected by the Android Keystore on
  Android, and the system's credential storage on Windows and Linux. They are
  never written to the content database or to a settings export.

## Network connections

Courrier connects only to what you set up, plus the mail setup lookups below:

- **Your mail server**, over IMAP with TLS or STARTTLS. Your password is sent
  only after the connection is encrypted. You can enter an SMTP server with an
  account; this version does not send mail.
- **Your Nextcloud**, at the HTTPS address you enter: calendars (CalDAV),
  contacts (CardDAV), Notes and News. Changes you make, such as completing a
  task or editing a note, are written back there.
- **Feeds you add**, at their HTTPS addresses.
- **Mail setup.** When Courrier sets up a mail account automatically, it looks
  up the domain of your address (the part after the @): first in Mozilla's
  provider database at `autoconfig.thunderbird.net`, then at
  `autoconfig.<domain>` and `<domain>/.well-known/autoconfig`, then in DNS.
  Only the domain is sent; your username and password are not.
- **Remote images in mail are blocked.** Courrier fetches nothing from a
  message's links or images until you choose Show Images for that message.
- Authenticated requests require HTTPS and do not follow redirects to another
  server.
- Links in Settings → About open in your browser only when you tap them.

## No analytics or tracking

Courrier contains no analytics, advertising, crash-reporting or tracking code,
and needs no Établi account.

## Deleting your data

- **Disconnect and Keep Cache** in Accounts removes an account's password and
  stops syncing; the cached content stays readable on the device.
- **Remove** a feed deletes the subscription and its cached articles. Notes can
  be deleted one by one.
- Deleting the app removes the database and settings. iOS can keep Keychain
  items after an app is deleted, so disconnect first if you want the
  passwords removed as well. Courrier has no full content export yet, so keep
  your server-side backups.
- Mail and data on your servers are not affected.
