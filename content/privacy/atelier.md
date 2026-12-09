---
title: "Atelier privacy"
app: "Atelier"
tool: "/outils/atelier"
description: "What Atelier stores on your device, which servers it connects to, and how to delete its data."
summary: "R, Python and Shiny apps run on the device. The network is used only when you install a package or import an app from a URL."
lede: "Atelier runs R, Python and Shiny apps on your device. Your scripts and data stay there, the network is used only when you install a package or import an app from a URL, and the app has no analytics or tracking."
checked: 2026-12-09
---

## On your device

- Your workspace (scripts and data files) is stored in the app's documents
  folder. Settings are stored in a small local database. Neither is encrypted
  by the app, and both may be included in device backups.
- Console output and plots are kept in memory while the app runs.
- Imported Shiny apps and their prepared files are stored in the app's support
  folder and listed in the same local database. Like your workspace, they are
  not encrypted by the app and may be included in device backups.
- R (WebR), Python (Pyodide) and shinylive are bundled with the app. They run in an
  embedded web view and are served to it by a small web server inside the app
  that listens only on the device itself (`127.0.0.1`), not on your network.
- On iPhone and iPad, App Lock (off unless you turn it on) uses Face ID,
  Touch ID or your passcode through iOS. Atelier only learns whether unlocking
  succeeded.

## Passwords and tokens

None. Atelier has no sign-in and asks for no password or token.

## Network connections

The bundled examples, sample apps and runtimes work offline. Atelier itself
connects only when you install a package or import an app from a URL:

- **R packages** are downloaded from the WebR package repository,
  `repo.r-wasm.org`.
- **Python packages** are downloaded from the Python Package Index (PyPI)
  through micropip.
- **Import from URL.** Atelier downloads a Shiny app as a `.zip` from the
  address you type, and from nowhere else. Plain `http://` addresses are
  downloaded without encryption.
- **Packages a Shiny app needs.** If an imported app needs R packages that are
  not bundled, Atelier tells you before launch. If you launch it anyway, the R
  runtime fetches them from `repo.r-wasm.org`.
- **Code you run can make its own requests.** Scripts and Shiny apps run with
  the web view's network access, so code that downloads data or calls a web
  service does so. Atelier is not a sandbox for untrusted code.
- Sharing a file goes through the system share sheet, only when you choose
  it.
- Links in Settings → About open in your browser only when you tap them.

## No analytics or tracking

Atelier contains no analytics, advertising, crash-reporting or tracking code,
and needs no Établi account.

## Deleting your data

- **Delete** in Files removes a file or a folder with its contents.
- **Delete App** removes an imported Shiny app and its prepared files.
- **Clear Console**, **Clear Output** and **Clear Plots** empty those views.
- Deleting the app removes your workspace and settings.
