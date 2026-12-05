---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c5a0df1d70d4d04058b7c815085c396be98fdc0301047a02db967b3754f24f2d
symbol: engine:Inno.Scene:M:Inno.Scene.SceneManager.LoadSceneAdditive(Inno.Scene.GameScene,System.Boolean,System.Action{Inno.Scene.GameScene})
title: SceneManager.LoadSceneAdditive
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 4f474e433f08ee8f56573f43fa0f394e5d96637680e187c7cd8c9c132dff4f86
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `scene`:** The scene to load additively.

**Parameter `makeActive`:** Whether the loaded scene becomes active.

**Parameter `initialize`:** Optional owner-thread initialization of the unloaded candidate before activation callbacks. Mutate only the candidate; failure destroys it without replacing previously loaded scenes.
