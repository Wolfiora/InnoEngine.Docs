---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bd795a7cd25c8beb6af3020739782eeaf6de4efdb72c4502cb1c874f5a2d3278
symbol: scripting:Inno.Scene:M:InnoEngine.Scene.GameScene.CreateObject(System.String,InnoEngine.Mathematics.Vector3,InnoEngine.Scene.Transform,System.String,InnoEngine.Scene.GameLayer)
title: GameScene.CreateObject
kind: api
owners:
- Inno.Scene
apiSurface: editor-script
sourceFingerprint: eb9a818aede9cb05a0798986a41b55ec3f696da26846969763d80986f617308d
apiScope: Runtime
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
