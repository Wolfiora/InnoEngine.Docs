---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.298a7afb3ab03d89ad9ff40414904433b92d06432ad129d014ca4d83657855ad
symbol: engine:Inno.Scene:M:Inno.Scene.World.LoadSceneAdditive(Inno.Scene.GameScene,System.Boolean,System.Action{Inno.Scene.GameScene})
title: World.LoadSceneAdditive
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: f9bdb314348f10c3bed1eb66bb7ba2585f1dcae4c03fd2569fbdb08b68646ac7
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
