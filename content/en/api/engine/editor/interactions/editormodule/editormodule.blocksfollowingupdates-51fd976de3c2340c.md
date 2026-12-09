---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.51fd976de3c2340cf621eacf14072ca7ebd9603f867d6d04913aebbcba3c8894
symbol: engine:Inno.Editor.Interactions:P:Inno.Editor.Interactions.EditorModule.blocksFollowingUpdates
title: EditorModule.blocksFollowingUpdates
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 43b6b6831b1a87b04492a0aa5fe4de6e45561bd444858760e2ba8a9ed34b42f2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

A module may return `true` while completing a project-wide bootstrap or atomic transition that later modules must not observe partially. Panels and modals remain drawable.
