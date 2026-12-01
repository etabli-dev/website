---
title: "BranchXO"
gloss: "game"
weight: 11
family: jeux
icon: icon-branchxo.svg
repo: "etabli-dev/etabli-branchxo"
site: "https://etabli-dev.github.io/etabli-branchxo/"
summary: "Multiverse tic-tac-toe: scrub back through the timeline and branch into another game."
etymology: "Branches and noughts and crosses: every move can open a new timeline."
platforms: "Android · iOS · Web · Desktop"
stack: "React Native · Expo · Tauri"
licence: "AGPL-3.0-only, or a commercial licence"
release: 1
---

## What it does

Every move is recorded on an explicit timeline. You can scrub back to any past
move and branch into a parallel universe by playing differently, so a game is a
tree of universes, not a single line.

- Replay, alternative branches, an AI opponent and probability views.
- Runs entirely offline.

## Where it stands

An Android development build (v0.1.0) is on GitHub Releases. The browser and
Tauri desktop builds run from source.

## Privacy

BranchXO makes no network connections. The game is saved on the device; there is
no analytics or tracking. Details: [what BranchXO stores and
sends](../../privacy/branchxo/).
