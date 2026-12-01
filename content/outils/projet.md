---
title: "Projet"
gloss: "project"
weight: 7
family: services
icon: icon-projet.svg
repo: "etabli-dev/etabli-projet"
site: "https://etabli-dev.github.io/etabli-projet/"
summary: "Your OpenProject projects and assigned work packages."
etymology: "A projet is a plan cast forward: what is meant to be built."
platforms: "Android · iOS"
stack: "Swift · Kotlin"
licence: "AGPL-3.0-only, or a commercial licence"
release: 1
---

## What it does

Projet lists your OpenProject projects and the work packages assigned to you.

- iOS also browses and searches a project's work packages and edits
  work-package subjects, with lock-version handling.
- Needs your own HTTPS server and API token.

## Where it stands

A debug-signed Android development APK (v0.1.0) is on GitHub Releases. Changing
assignments is not implemented.

## Privacy

Projet connects only to your OpenProject server. The API token stays in the
Keychain or the Android Keystore; there is no analytics or tracking. Details:
[what Projet stores and sends](../../privacy/projet/).
