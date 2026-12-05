---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.163739b025169b45aa99308409d1c70217f292f0cdbc321d3ac50bd1fa6c07ab
symbol: engine:Inno.Scene:M:Inno.Scene.SceneWorld.LoadSceneAdditive(Inno.Scene.GameScene,System.Boolean,System.Action{Inno.Scene.GameScene})
title: SceneWorld.LoadSceneAdditive
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 7453f82fade2f16925607d08ba0bd6dc55c50d82d4cf2416863610e93493b39a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `scene`:** The scene to load additively.

**Parameter `makeActive`:** Whether the loaded scene becomes active.

**Parameter `initialize`:** Optional synchronous initialization before publication and activation callbacks. The scene must be unloaded; edit its members without loading it elsewhere or retaining it. Failure destroys the candidate and preserves previously loaded scenes. The callback runs in the caller's session execution scope.
