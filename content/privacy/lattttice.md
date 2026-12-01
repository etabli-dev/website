---
title: "Lattttice privacy"
app: "Lattttice"
tool: "/outils/lattttice"
description: "What Lattttice stores on your device and how to delete it. Lattttice makes no network connections."
summary: "No network connections, no account. Your game stays on the device."
lede: "Lattttice is played entirely on your device. It saves your game and settings there, makes no network connections, and has no analytics or tracking."
checked: 2026-12-01
---

## On your device

- The current game and your settings are saved in the app's local storage
  (`AsyncStorage` on iOS and Android, the web view's local storage in the browser and desktop builds).
- On iPhone and iPad, App Lock (off unless you turn it on) uses Face ID,
  Touch ID or your passcode through iOS. Lattttice only learns whether
  unlocking succeeded.

## Passwords and tokens

None. Lattttice has no sign-in and asks for no account, name or other
identifier.

## Network connections

Lattttice contains no networking code and makes no network connections. The
opponent is computed on the device.

- Links in Settings → About open in your browser only when you tap them.

## No analytics or tracking

Lattttice contains no analytics, advertising, crash-reporting or tracking code,
and needs no Établi account.

## Deleting your data

- **New Game** replaces the saved game.
- Deleting the app removes the saved game and settings. In the browser build,
  clearing the site's data does the same.
