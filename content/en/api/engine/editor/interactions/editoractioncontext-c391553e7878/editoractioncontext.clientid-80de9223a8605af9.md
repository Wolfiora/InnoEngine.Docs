---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.80de9223a8605af9670a4450144bd3a472be8a177605928373fbe1ffa59c374a
symbol: engine:Inno.Editor.Interactions:P:Inno.Editor.Interactions.EditorActionContext.clientID
title: EditorActionContext.clientID
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 31250378dcc214f3863927144e83406b4317db63fd4651df480f58d8326832df
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Features use this identity to authorize client-owned activities. It is not a cross-workspace handle. Actions creating activities must reject an empty identity and retire them when the client disconnects.
