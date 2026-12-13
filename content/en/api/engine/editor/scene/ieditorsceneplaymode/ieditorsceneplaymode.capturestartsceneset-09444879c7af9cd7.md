---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.09444879c7af9cd79a22e0cfa05bdd29fd654df5f66d296987fc2a3c21c26f51
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.IEditorScenePlayMode.CaptureStartSceneSet(System.Int32,System.Int32,System.Threading.CancellationToken)
title: IEditorScenePlayMode.CaptureStartSceneSet
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: f49d6965ccd12f387494706900badb542dc1e43586ac3a2c6b12e820166631ed
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `maximumScenes`:** Maximum scene count accepted by the receiving owner.

**Parameter `maximumBytes`:** Maximum combined encoded size accepted by the receiving owner.

**Parameter `cancellationToken`:** Cancels capture before or between scene payloads.

## Returns

The persistent active-scene identity and detached payloads. Capture does not change scene presentation.

## Exceptions

**Exception `T:System.InvalidOperationException`:** A Play presentation transition is underway or a Play session is already presented.
