---
title: "Projet privacy"
app: "Projet"
tool: "/outils/projet"
description: "What Projet stores on your device, which servers it connects to, and how to delete its data."
summary: "Your OpenProject server, with a personal API token kept in the Keychain, and your Établi hub for the assistant."
lede: "Projet lists your OpenProject projects and work packages. It keeps the server address and API token on your device, connects only to the OpenProject server you enter and, for the optional assistant, your own Établi hub, and has no analytics or tracking."
checked: 2026-12-09
---

## On your device

- The server address and display options are stored as app preferences.
- Projects and work packages are loaded for viewing while you use the app.
  Projet does not synchronise them in the background.
- On iPhone and iPad, App Lock (off unless you turn it on) uses Face ID,
  Touch ID or your passcode through iOS. Projet only learns whether unlocking
  succeeded.

## Passwords and tokens

- On iOS, the server address, your personal API token and the way your server
  accepts it are stored together in one Keychain item, readable only on this
  device after it has been unlocked once since starting.
- On Android, the token is encrypted with an app-specific key in the Android
  Keystore, bound to the server it was entered for, and excluded from backups.
- Projet does not use OAuth and asks for no password.

## Network connections

Projet connects only to the OpenProject server you enter and, for the assistant, your Établi hub:

- **Your OpenProject server**, over HTTPS with normal certificate checks.
  Projet sends your token as a bearer token. If the server refuses that while
  connecting, Projet tries the form older servers expect once, at the same
  address.
- Changes you make, such as a new work-package subject, are sent to that
  server when you save them. Redirects that would carry your credentials to
  another address are refused.
- **Your Établi hub, for the assistant.** On iPhone and iPad, the Assistant
  button connects to an Établi hub, a server you run yourself, at the address in
  Settings → Assistant, which is stored with the app preferences. Projet asks
  the hub whether the assistant is set up, in a request that carries no content
  and names only the app and its version, and shows the button only when it is.
  Only when you tap Start does Projet send your request to the hub. From a work
  package, it also sends the numbers of the work package and its project.
  Nothing else from the app goes along. The hub reads what the assistant needs
  from your servers under the rules set there and passes the request to the
  language models configured on it. Changes the assistant proposes are made only
  after you approve them. Runs and saved templates stay on the hub; Projet keeps
  no copy of them.
- Links in Settings → About open in your browser only when you tap them.

## No analytics or tracking

Projet contains no analytics, advertising, crash-reporting or tracking code, and
needs no Établi account.

## Deleting your data

- **Disconnect** in Settings removes the token and the server address.
- Deleting the app removes its preferences. iOS can keep Keychain items after
  an app is deleted, so disconnect first if you want the token removed as well.
- Your projects and work packages on the OpenProject server are not affected.
