---
title: "Doc"
gloss: "document"
weight: 5
family: services
icon: icon-doc.svg
summary: "Search your Paperless-ngx documents from your phone."
etymology: "Short for document: the paper itself, filed and findable."
platforms: "Android · iOS"
stack: "Kotlin · Swift"
licence: "AGPL-3.0-only, or a commercial licence"
---

## What it does

Doc searches document metadata on your own Paperless-ngx server and combines
tag, correspondent and document-type filters.

- Shows titles, dates, original filenames and tags.
- On iOS, downloaded originals open in Quick Look.
- Needs your own HTTPS server and API token.

## Where it stands

Coming soon. Doc is in preparation and not yet available. Desktops are not a
target; use the Paperless-ngx web interface there.

## Privacy

Doc connects only to your Paperless-ngx server, an optional chat server you set
up and scanners on your local network. Tokens stay in the Keychain or the
Android Keystore; there is no analytics or tracking. Details: [what Doc stores
and sends](../../privacy/doc/).
