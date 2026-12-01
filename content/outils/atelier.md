---
title: "Atelier"
gloss: "workshop"
weight: 1
family: recherche
icon: icon-atelier.svg
summary: "Run R and Python on your phone, fully offline."
etymology: "An atelier is a workshop: the room where the actual making happens."
platforms: "Android · iOS"
stack: "Flutter · WebR · Pyodide"
licence: "AGPL-3.0-only, or a commercial licence"
---

## What it does

Atelier is an offline polyglot workspace. R (through WebR) and Python
(through Pyodide) run as switchable kernels inside an embedded runtime and
share one virtual filesystem.

- numpy, pandas, scipy, matplotlib and scikit-learn come bundled.
- Base-R and matplotlib plots can be captured as PNG.
- Scripts and data stay on the device.

## Where it stands

Coming soon. Atelier is in preparation and not yet available. Desktops are not a
target: they already have native R and Python. Runtime licences (WebR is GPL)
are listed in the app's third-party notices.

## Privacy

Atelier runs your code on the device and uses the network only when you install
a package. There is no analytics or tracking. Details: [what Atelier stores and
sends](../../privacy/atelier/).
