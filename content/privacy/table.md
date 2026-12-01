---
title: "Table privacy"
app: "Table"
tool: "/outils/table"
description: "What Table stores on your device, which servers it connects to, and how to delete its data."
summary: "Your SeaTable server, with a base API token kept in the Keychain."
lede: "Table shows the rows of one SeaTable base. It keeps the server address and API token on your device, connects only to the SeaTable server you enter, and has no analytics or tracking."
checked: 2026-12-01
---

## On your device

- The server address and display options are stored as app preferences.
- Tables and rows are loaded for viewing while you use the app. Table does not
  synchronise them in the background.
- On iPhone and iPad, App Lock (off unless you turn it on) uses Face ID,
  Touch ID or your passcode through iOS. Table only learns whether unlocking
  succeeded.

## Passwords and tokens

- On iOS, the server address and the base API token are stored together in
  one Keychain item, readable only on this device after it has been unlocked
  once since starting.
- On Android, the token is encrypted with an app-specific key in the Android
  Keystore, bound to the server it was entered for, and excluded from backups.

## Network connections

Table connects only to the SeaTable server you enter:

- **Your SeaTable server**, over HTTPS with normal certificate checks. Table
  exchanges your base API token there for a short-lived access token.
- **The base server address that SeaTable returns** for your base, which
  serves the tables and rows. Redirects that would carry your credentials to
  another address are refused.
- On Android the address field starts with SeaTable's hosted service,
  `cloud.seatable.io`. Replace it with your own server's address if you run
  one.
- Links in Settings → About open in your browser only when you tap them.

## No analytics or tracking

Table contains no analytics, advertising, crash-reporting or tracking code, and
needs no Établi account.

## Deleting your data

- **Disconnect** in Settings removes the token and the server address.
- Deleting the app removes its preferences. iOS can keep Keychain items after
  an app is deleted, so disconnect first if you want the token removed as well.
- The rows on your SeaTable server are not affected.
