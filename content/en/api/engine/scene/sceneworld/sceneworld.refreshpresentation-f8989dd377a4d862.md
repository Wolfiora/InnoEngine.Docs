---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f8989dd377a4d862ca5119bb82db299661dbe865b486d0f91f78d3da3c037abd
symbol: engine:Inno.Scene:M:Inno.Scene.SceneWorld.RefreshPresentation(Inno.Scene.GameScene,System.ReadOnlySpan{System.Byte},Inno.Core.Serialization.SerializationRegistry,Inno.Core.Serialization.SerializationContext)
title: SceneWorld.RefreshPresentation
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 1bab3b3ae4dda77430769f6b409e55614d487ae08ffccd68e9de8c42e183a9ea
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `scene`:** The loaded presentation scene. Members keep their live identities when the graph can be refreshed in place.

**Parameter `snapshot`:** Serialized state for the same persistent scene.

**Parameter `serialization`:** The active serialization registry of the presentation owner.

**Parameter `context`:** The asset and reference resolution services for this world.

## Remarks

Retire the presentation if restoration fails. Structural replacements invalidate previous member addresses.
