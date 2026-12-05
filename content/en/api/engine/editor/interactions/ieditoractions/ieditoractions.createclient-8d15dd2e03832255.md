---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8d15dd2e038322550a36031bdc48577e5e10af24ecb7239dfd999e7ae36930f4
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorActions.CreateClient
title: IEditorActions.CreateClient
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 9da08e88fbe00bf1dd9e2692a87c892776e93cb2a58c17198d01d6cade5be02d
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
