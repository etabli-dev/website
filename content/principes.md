---
title: "Principes"
description: "How the Établi tools are built: local first, no tracking, stated scope."
lede: "The rules every tool on the bench follows."
---

## Your device, your server

The suite has no shared hosted account and no Établi backend. Server clients
(Doc, Table, Projet) connect only to the services you configure
and need your own credentials. Each app's [privacy page](../privacy/) sets
out how credentials are stored, what is kept on the device and which hosts are
contacted.

## No tracking

The suite has no analytics service of its own. This
website uses self-hosted, cookie-free statistics; see the
[privacy notice](../datenschutz/).

## Offline where it can be

Games, Doc's LaTeX reference and the bundled examples in Atelier run without a
network. Imported scripts, Shiny apps and checked web pages can request
external resources: Atelier is not a sandbox for untrusted code.

## Stated scope

Each tool's page says what it does and what is not implemented yet. All tools
are in preparation and coming soon; none is available yet, and this site will
say when one is.

## One family

The tools share the Coder design system: the green tile with one white
line-glyph, restrained borders, monospaced values, and light, dark and system
themes. A shared design does not mean identical features; platform behaviour
and accessibility are checked per app.

## Licences

Since 22 November 2026 the apps (Atelier, Doc, Table, Projet,
Focus, BranchXO and Lattttice) are dual-licensed: the
GNU Affero General Public License, version 3 only (AGPL-3.0-only), or a
commercial licence from the copyright holder (etabli.dev@outlook.com). Recueil
is proprietary, all rights reserved. Courrier and Nuage were archived on 8 December 2026, Plume and Vitrine on 9 December 2026 after Doc and Atelier took over their features; their published sources keep these licences. Versions published earlier remain
under their earlier licences (Apache-2.0; AGPL-3.0 for Recueil). Third-party components
keep their own licences; Atelier lists WebR (GPL)
and its other runtime components in the app's third-party notices.
