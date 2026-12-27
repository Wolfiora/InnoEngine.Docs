---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3664de1d64638c8717ecbe146594e14c5b8dfbf5f8fe0d1801e99e5e1e6722e2
symbol: scripting:Inno.Scene:M:InnoEngine.Scene.World.FindCommitted``1(System.Guid)
title: World.FindCommitted
kind: api
owners:
- Inno.Scene
apiSurface: editor-script
sourceFingerprint: 178c34f774cc55d1d3c320723fa88191b2fc33eee52e757f9026024ee619dcdf
apiScope: Runtime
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
