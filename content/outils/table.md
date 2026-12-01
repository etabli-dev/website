---
title: "Table"
gloss: "table"
weight: 6
family: services
icon: icon-table.svg
repo: "etabli-dev/etabli-table"
site: "https://etabli-dev.github.io/etabli-table/"
summary: "Browse the tables and rows of a SeaTable base."
etymology: "A table, in both senses: the piece of furniture and the grid of rows."
platforms: "Android · iOS"
stack: "Kotlin · Swift"
licence: "AGPL-3.0-only, or a commercial licence"
release: 1
---

## What it does

Table browses the tables and rows of one configured SeaTable base.

- Android shows the first 100 rows with complete column values.
- iOS shows up to 500 rows with a local text filter.

## Where it stands

A debug-signed Android development APK (v0.1.0) is on GitHub Releases. Editing
rows and choosing between several bases are not exposed yet, and further
pagination is deferred.

## Privacy

Table connects only to your SeaTable server. The API token stays in the Keychain
or the Android Keystore; there is no analytics or tracking. Details: [what Table
stores and sends](../../privacy/table/).
