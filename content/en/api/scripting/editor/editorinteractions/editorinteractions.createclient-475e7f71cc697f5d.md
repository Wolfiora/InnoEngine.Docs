---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.475e7f71cc697f5db51189446769bc7e06e8e370cb937f59a673e0d048b645e8
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorInteractions.CreateClient
title: EditorInteractions.CreateClient
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 64b73a5880dd91d5d1381abcdb9a9837b779c0ef5049b43e251f1821c377c0ac
apiScope: Editor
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
