---
title: "Vitrine privacy"
app: "Vitrine"
tool: "/outils/vitrine"
description: "What Vitrine stores on your device, which servers it connects to, and how to delete its data."
summary: "Shiny apps run on the device. Downloads only from addresses you type."
lede: "Vitrine runs Shiny apps on your device. The apps you import stay there, Vitrine downloads only from an address you type, and it has no analytics or tracking."
checked: 2026-12-01
---

## On your device

- Imported apps and their prepared files are stored in the app's support
  folder, with a small local database listing them. Settings are stored as app
  preferences. None of this is encrypted by the app, and it may be included in
  device backups.
- R (WebR) and shinylive are bundled with the app. Apps run in an embedded web
  view and are served to it by a small web server inside the app that listens
  only on the device itself (`127.0.0.1`), not on your network.
- On iPhone and iPad, App Lock (off unless you turn it on) uses Face ID,
  Touch ID or your passcode through iOS. Vitrine only learns whether unlocking
  succeeded.

## Passwords and tokens

None. Vitrine has no sign-in and asks for no password or token.

## Network connections

The bundled sample apps work offline. Vitrine itself connects only in these
cases:

- **Import from URL.** Vitrine downloads a `.zip` from the address you type,
  and from nowhere else. Plain `http://` addresses are downloaded without
  encryption.
- **Packages that are not bundled.** If an imported app needs R packages that
  Vitrine does not include, it tells you before launch. If you launch it
  anyway, the R runtime fetches them from the WebR package repository,
  `repo.r-wasm.org`.
- **Apps you run can make their own requests.** An imported app runs with the
  web view's network access, so an app that loads data from the web does so.
  Vitrine is not a sandbox for untrusted code.
- Files shared into Vitrine from other apps arrive through the system share
  sheet.
- Links in Settings → About open in your browser only when you tap them.

## No analytics or tracking

Vitrine contains no analytics, advertising, crash-reporting or tracking code,
and needs no Établi account.

## Deleting your data

- **Delete App** removes an imported app and its prepared files.
- Deleting Vitrine removes all imported apps and settings.
