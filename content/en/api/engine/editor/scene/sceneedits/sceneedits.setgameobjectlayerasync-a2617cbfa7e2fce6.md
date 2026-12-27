---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a2617cbfa7e2fce6071e9a46fbb5cbdb55a88d8b3709f45609ac5af98a6fbf0e
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.SetGameObjectLayerAsync(Inno.Editor.Scene.SceneObjectSnapshot,Inno.Scene.Layers.GameLayer,System.Threading.CancellationToken)
title: SceneEdits.SetGameObjectLayerAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 7b4c29a7429f83fde8509f9b42f2da59335ddfd9d8bb4abde181dba3bcf537bd
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** The exact object snapshot returned by SceneQueries.

**Parameter `layer`:** The project layer slot to assign.

**Parameter `cancellationToken`:** Cancels before the owner admits the edit.

## Returns

The owner outcome; an identical layer does not record History.
