---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e3c68f8f0b74c8e8eebbf8c888913b6623d3aca617ecac507c212141752730a7
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorInteractions.CreateClient
title: EditorInteractions.CreateClient
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: b9e7da11450cefc973fc0b3b25ae1eecef23dabe53bb8afb2f9aef98ffa3da5f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Returns

A caller-owned client; transport owners dispose it on disconnect before releasing their workspace.

## Remarks

Clients share this catalog, action router and history. They do not create another command implementation.
