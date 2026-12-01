---
title: "Atelier privacy"
app: "Atelier"
tool: "/outils/atelier"
description: "What Atelier stores on your device, which servers it connects to, and how to delete its data."
summary: "R and Python run on the device. The network is used only when you install a package."
lede: "Atelier runs R and Python on your device. Your scripts and data stay there, the network is used only when you install a package, and the app has no analytics or tracking."
checked: 2026-12-01
---

## On your device

- Your workspace (scripts and data files) is stored in the app's documents
  folder. Settings are stored in a small local database. Neither is encrypted
  by the app, and both may be included in device backups.
- Console output and plots are kept in memory while the app runs.
- R (WebR) and Python (Pyodide) are bundled with the app. They run in an
  embedded web view and are served to it by a small web server inside the app
  that listens only on the device itself (`127.0.0.1`), not on your network.
- On iPhone and iPad, App Lock (off unless you turn it on) uses Face ID,
  Touch ID or your passcode through iOS. Atelier only learns whether unlocking
  succeeded.

## Passwords and tokens

None. Atelier has no sign-in and asks for no password or token.

## Network connections

The bundled examples and runtimes work offline. Atelier itself connects only
when you install a package:

- **R packages** are downloaded from the WebR package repository,
  `repo.r-wasm.org`.
- **Python packages** are downloaded from the Python Package Index (PyPI)
  through micropip.
- **Code you run can make its own requests.** Scripts run with the web view's
  network access, so a script that downloads data or calls a web service does
  so. Atelier is not a sandbox for untrusted code.
- Sharing a file goes through the system share sheet, only when you choose
  it.
- Links in Settings → About open in your browser only when you tap them.

## No analytics or tracking

Atelier contains no analytics, advertising, crash-reporting or tracking code,
and needs no Établi account.

## Deleting your data

- **Delete** in Files removes a file or a folder with its contents.
- **Clear Console**, **Clear Output** and **Clear Plots** empty those views.
- Deleting the app removes your workspace and settings.
