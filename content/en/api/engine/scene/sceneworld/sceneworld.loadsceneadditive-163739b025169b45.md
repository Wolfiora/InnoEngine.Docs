---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.163739b025169b45aa99308409d1c70217f292f0cdbc321d3ac50bd1fa6c07ab
symbol: engine:Inno.Scene:M:Inno.Scene.SceneWorld.LoadSceneAdditive(Inno.Scene.GameScene,System.Boolean,System.Action{Inno.Scene.GameScene})
title: SceneWorld.LoadSceneAdditive
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: ec237cd90c71689cabba15ba59c949e7de5d478b75ed3a780c48bf3d0779f288
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `scene`:** The scene to load additively.

**Parameter `makeActive`:** Whether the loaded scene becomes active.

**Parameter `initialize`:** Optional synchronous initialization before publication and activation callbacks. The scene must be unloaded; edit its members without loading it elsewhere or retaining it. Failure destroys the candidate and preserves previously loaded scenes. The callback runs in the target world's execution scope. A successful candidate becomes visible through loaded-scene and committed-member queries after activation returns.
