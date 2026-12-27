---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f180f643d5fc8a4d412dd8d0caf6889ea499819fcd2d3e7c1f6bbd1d644ea72e
symbol: engine:Inno.Scene:M:Inno.Scene.World.LoadScene(Inno.Scene.GameScene)
title: World.LoadScene
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: e2c8ae874e55a6b3552902288a2915c5b254c36187ba7ec08a00b38d41fabd7f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `scene`:** The scene to load.

## Remarks

Candidate activation completes before the current scene set is replaced. An activation failure preserves the old scenes. Once the new set is published, failures retiring old scenes are reported to the caller.
