---
title: "Nuage"
gloss: "cloud"
weight: 8
family: services
icon: icon-nuage.svg
repo: "etabli-dev/etabli-nuage"
site: "https://etabli-dev.github.io/etabli-nuage/"
summary: "Check a CSV of links and keep the results, with optional Nextcloud storage."
etymology: "A nuage is a cloud, here one you host yourself."
platforms: "Android · iOS · Desktop preview"
stack: "Kotlin · Swift · Compose Desktop"
licence: "AGPL-3.0-only, or a commercial licence"
release: 0
---

## What it does

Nuage imports a CSV of URLs, locally or from a Nextcloud WebDAV path, and checks
each link in turn. Results are saved, shared as CSV or uploaded back to
Nextcloud.

## Where it stands

Builds from source. An Android development APK is prepared but not yet
published. The desktop preview has been built and checked on Linux. A contacts,
calendar and file browser are future work. Not affiliated with Nextcloud GmbH.

## Privacy

Nuage contacts the links you supply and, if you set it up, your Nextcloud.
Results stay on the device until you share or upload them; there is no analytics
or tracking. Details: [what Nuage stores and sends](../../privacy/nuage/).
