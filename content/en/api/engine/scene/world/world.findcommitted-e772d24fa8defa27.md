---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e772d24fa8defa27b13ffbb4bfef31dddc5f00af5482ba24b78de4bd1195a93b
symbol: engine:Inno.Scene:M:Inno.Scene.World.FindCommitted``1(System.Guid)
title: World.FindCommitted
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: bad398ff84cff1747092a14d3d1db95ee962085317e04eb8d2e1d5a32939a3a6
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TObject`:** The required scene element type.

## Parameters

**Parameter `persistentID`:** The durable identity to look up.

## Returns

The current compatible element, or `null` when it is unavailable or uncommitted.

## Remarks

Use within a session callback. Persistent lookup may resolve a new registration after reload.
