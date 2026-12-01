---
title: "Nuage privacy"
app: "Nuage"
tool: "/outils/nuage"
description: "What Nuage stores on your device, which servers it connects to, and how to delete its data."
summary: "The links you ask it to check, and optionally your own Nextcloud with an app password."
lede: "Nuage checks the links in a CSV file you choose. It keeps results on your device, contacts only the links you supply and, if you set it up, your own Nextcloud, and has no analytics or tracking."
checked: 2026-12-01
---

## On your device

- On iOS and Android, each run's results are saved as CSV files in the app's
  storage: the checked addresses, outcomes, timings and a random install ID
  that Nuage creates on first launch. The install ID only labels your own
  result files. The desktop preview keeps results in memory until you export
  or upload them.
- A usage profile, if you import one from a text log, is stored as a local
  file.
- Results and the usage profile are not encrypted by the app and may be
  included in device backups. The CSV you import is read, never changed.
- Pages rendered in the foreground mode use a private web view that keeps no
  cookies or website data between checks.
- On iPhone and iPad, App Lock (off unless you turn it on) uses Face ID,
  Touch ID or your passcode through iOS. Nuage only learns whether unlocking
  succeeded.

## Passwords and tokens

- On iOS, your Nextcloud address, username and app password, and the install
  ID, are stored in the Keychain.
- On Android, they are stored in encrypted shared preferences whose key is in
  the Android Keystore. That file is excluded from backups.
- The desktop preview asks for the app password once per session and keeps it
  in memory only; it is never written to disk.
- Saved credentials are never sent to a different server: changing the
  server or username requires entering the password again.

## Network connections

- **The links you supply.** A run requests each address in your CSV, follows
  up to ten redirects, and records the result. In the foreground mode each page
  is rendered, so it can load its own resources, including from third parties.
  Plain `http://` links are checked without encryption.
- **Your Nextcloud, if you set it up**, at the HTTPS address you enter, with
  normal certificate checks: to fetch a CSV from a path you give and to upload
  a results file when you choose to. Authenticated transfers do not follow
  redirects.
- Results leave the device only when you share or upload them.
- Links in Settings → About open in your browser only when you tap them.

## No analytics or tracking

Nuage contains no analytics, advertising, crash-reporting or tracking code, and
needs no Établi account.

## Deleting your data

- **Disconnect** in Settings removes the Nextcloud credentials from the
  Keychain.
- **Clear Profile** in Settings deletes the usage profile.
- Deleting the app removes the saved results and preferences. iOS can keep
  Keychain items after an app is deleted, so disconnect first if you want the
  credentials removed as well.
- Files on your Nextcloud are not affected.
