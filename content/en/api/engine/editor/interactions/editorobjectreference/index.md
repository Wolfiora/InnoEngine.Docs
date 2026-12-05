---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cfbb36292b01192c3e00d9b14794db1ab57aafac1340b89d73806e67c86c775b
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorObjectReference
title: EditorObjectReference
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 3509d62111a9858c42c9ad778008056fc823ed4c41c78fdeecf9ffcea5e56d5d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The runtime address is scoped to its owning editor session. The persistent identity supports explicit identity recovery after Undo or reload; it never authorizes automatic name-based rebinding. A transport must validate its session before resolving this value.
