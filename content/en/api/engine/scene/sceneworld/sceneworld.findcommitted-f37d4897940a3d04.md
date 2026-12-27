---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f37d4897940a3d0498f95a26ca8e5c6f278286f26f19a714f4ecb641654ac98a
symbol: engine:Inno.Scene:M:Inno.Scene.SceneWorld.FindCommitted``1(System.Guid)
title: SceneWorld.FindCommitted
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 83bccf6b7087e3d25cfd97377d81cb81211c01e22f1ea768610996596fc8c6b2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TObject`:** The required scene element type.

## Parameters

**Parameter `persistentID`:** The durable identity to resolve in this session.

## Returns

The current compatible element, or `null` when it is unavailable or uncommitted.

## Remarks

Call on the owning session thread. Use the result only while its registration and membership remain valid. Persistent lookup can resolve a replacement after reload. Capture its runtime identity to bind one live registration.
