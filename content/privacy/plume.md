---
title: "Plume privacy"
app: "Plume"
tool: "/outils/plume"
description: "What Plume stores on your device and how to delete it. Plume makes no network connections."
summary: "No network connections, no account. Favourites stay on the device."
lede: "Plume works entirely offline. It keeps your favourites and recently used commands on your device, makes no network connections, and has no analytics or tracking."
checked: 2026-12-01
---

## On your device

- Your favourite commands (on iOS also the recently used ones) and display
  options are stored as app preferences: iOS UserDefaults, Android DataStore, or a
  `preferences.json` file in your user configuration folder on desktop. The
  operating system may include them in its device backups.
- The commands and snippets are bundled with the app.
- **Copy** puts the selected command on the system clipboard only when you tap
  it.
- On iPhone and iPad, App Lock (off unless you turn it on) uses Face ID,
  Touch ID or your passcode through iOS. Plume only learns whether unlocking
  succeeded.

## Passwords and tokens

None. Plume has no sign-in and asks for no password or token.

## Network connections

Plume contains no networking code and makes no network connections. The Android
app does not request internet access.

- On iPhone and iPad, **Open Overleaf Projects** in Settings opens
  overleaf.com in Safari's in-app browser when you tap it. That page is
  Overleaf's, under Overleaf's privacy policy; Plume does not read it.
- Links in Settings → About open in your browser only when you tap them.

## No analytics or tracking

Plume contains no analytics, advertising, crash-reporting or tracking code, and
needs no Établi account.

## Deleting your data

- Tap the star again to remove a favourite.
- Deleting the app removes its favourites, recent commands and preferences. On
  desktop, delete the `preferences.json` file as well if you remove the app.
