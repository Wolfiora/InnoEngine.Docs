---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.91ffdafd195df52b28460452e0ee4e0a18b8d8611436c4a1141fe71be20ff7ba
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.IEditorActions.CreateClient
title: IEditorActions.CreateClient
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 9ed1c569e520b63111a4b513f28240203f56c2d9222b4e0b858de293ac29c512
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
