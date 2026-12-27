---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5735c9c41f71ed93a4c24b8c294e966032d1aa157bc1b24b8a8066883951a335
symbol: engine:Inno.Scene:M:Inno.Scene.GameScene.CreateObject(System.String,Inno.Core.Mathematics.Vector3,Inno.Scene.Components.Transform,System.String,Inno.Scene.Layers.GameLayer)
title: GameScene.CreateObject
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: fcb4aa637299feb6c55011be96a00190a00d982c2605bdd5d1fceac473dae8db
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `name`:** The initial object name.

**Parameter `localPosition`:** The finite position relative to the destination parent.

**Parameter `parent`:** An optional parent in this scene.

**Parameter `tag`:** The nonblank initial tag.

**Parameter `layer`:** The initial object layer.

## Returns

The initialized object.

## Exceptions

**Exception `T:System.ArgumentException`:** The name or tag is blank or a position coordinate is not finite.
