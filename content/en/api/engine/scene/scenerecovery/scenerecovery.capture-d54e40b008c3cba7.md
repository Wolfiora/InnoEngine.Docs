---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d54e40b008c3cba792d97666e5654a3e6ad6fc5d9c3b25774658ef9b375c6cf2
symbol: engine:Inno.Scene:M:Inno.Scene.SceneRecovery.Capture(Inno.Scene.GameScene,Inno.Core.Serialization.SerializationRegistry,Inno.Core.Serialization.SerializationSnapshot,System.Boolean)
title: SceneRecovery.Capture
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 70be023a988841ffbe1df03b7f83900ce0f83cb263711c2dd93427aad0b68c09
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `scene`:** Current source scene on its owner thread.

**Parameter `serialization`:** Registry of the current deployment.

**Parameter `snapshot`:** The matching complete snapshot.

**Parameter `sameDeployment`:** Allows retaining prefab connections without reauthoring overrides.

## Returns

A detached projection, or null before any script getter runs if the layout cannot be reused.
