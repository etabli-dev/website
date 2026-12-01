---
title: "BranchXO privacy"
app: "BranchXO"
tool: "/outils/branchxo"
description: "What BranchXO stores on your device and how to delete it. BranchXO makes no network connections."
summary: "No network connections, no account. Your game stays on the device."
lede: "BranchXO is played entirely on your device. It saves your game and settings there, makes no network connections, and has no analytics or tracking."
checked: 2026-12-01
---

## On your device

- The current game, with its move history and every branched timeline, and
  your settings are saved in the app's local storage (`AsyncStorage` on iOS and
  Android, the web view's local storage in the browser and desktop builds).
- On iPhone and iPad, App Lock (off unless you turn it on) uses Face ID,
  Touch ID or your passcode through iOS. BranchXO only learns whether unlocking
  succeeded.

## Passwords and tokens

None. BranchXO has no sign-in and asks for no account, name or other
identifier.

## Network connections

BranchXO contains no networking code and makes no network connections. The
opponent and the probability views are computed on the device.

- Links in Settings → About open in your browser only when you tap them.

## No analytics or tracking

BranchXO contains no analytics, advertising, crash-reporting or tracking code,
and needs no Établi account.

## Deleting your data

- **New Game** replaces the saved game.
- Deleting the app removes the saved game and settings. In the browser build,
  clearing the site's data does the same.
