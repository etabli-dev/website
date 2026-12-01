---
title: "Recueil privacy"
app: "Recueil"
tool: "/outils/recueil"
description: "What the Recueil apps store on your device, which servers they connect to, and how to delete their data."
summary: "Your own Recueil server, with an optional token. Barcode scanning uses Google's on-device ML Kit."
lede: "The Recueil apps for iPhone, iPad, Android and desktop are clients of a Recueil server you run yourself. They keep the server address and token on your device, connect only to that server, and have no analytics or tracking of their own."
checked: 2026-12-01
---

## On your device

- The server address and your appearance settings are stored as app
  preferences (on desktop, in a `settings.json` file that holds only the
  server address).
- Documents, photos, files and ISBNs you capture on the phone wait in a queue
  on the device until your server accepts them. A capture the server refuses
  stays in the queue with the reason.
- Your library itself lives on your server. The apps do not keep an offline
  copy of it.
- On iPhone and iPad, App Lock (off unless you turn it on) uses Face ID,
  Touch ID or your passcode through iOS. Recueil only learns whether unlocking
  succeeded.

## Passwords and tokens

- The optional API token is stored in the Keychain on iPhone and iPad, in
  storage protected by the Android Keystore on Android, and in the system
  credential store on desktop (the Keychain on macOS, Credential Manager on
  Windows, the Secret Service on Linux). It is never written to the app
  preferences or the settings file.

## Network connections

- **Your Recueil server**, at the address you enter (on the phone, HTTPS
  only), with your token if you gave one. Captures are uploaded there, and the
  library is read from there. On the first desktop start the address is
  `http://127.0.0.1:3000`, a server on the same computer.
- What your server itself contacts, for example to check references against
  open scholarly databases, is set up on the server, not in the app.
- **Google ML Kit for scanning.** Scanning an ISBN barcode uses Google's ML Kit,
  as does the document scanner on Android (on iPhone and iPad, document
  scanning uses Apple's VisionKit). ML Kit processes the image on the device
  and does not send it to Google. Google states that ML Kit may contact Google's
  servers for fixes and updated models, and sends metrics about the
  performance and use of the ML Kit APIs to Google; see Google's
  [ML Kit terms](https://developers.google.com/ml-kit/terms).
- Links, such as a DOI or Settings → About, open in your browser only when you
  tap them.

## No analytics or tracking

Recueil contains no analytics, advertising, crash-reporting or tracking code of
its own, and needs no Établi account. The ML Kit metrics described above are
the only exception, and they come from Google's library.

## Deleting your data

- **Discard** removes a capture from the queue before it is uploaded.
- Under Settings → Connection → **Change Server…**, saving without a token
  removes the stored token.
- Deleting the app removes its preferences and the capture queue. iOS can keep
  Keychain items after an app is deleted, so remove the token first if you want
  it gone as well. On desktop, the token stays in the system credential store
  until you remove it there.
- Your library on the server is not affected.
