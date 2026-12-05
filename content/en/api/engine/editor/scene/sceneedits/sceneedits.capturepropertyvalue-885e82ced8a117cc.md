---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.885e82ced8a117cc77b5302fc0d7783f722ea5dd516f88ccafb3d5a358508918
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.CapturePropertyValue(Inno.Scene.EngineObject,System.String)
title: SceneEdits.CapturePropertyValue
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: d0aba33e6b9ed4a911613e3cb805107afe3be9f0af448c2aef026259435a4cd9
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** Current object in this workspace's presented scene world.

**Parameter `propertyName`:** Exact declared property name; read-only visible properties may also be captured.

## Returns

A copied value whose mutable serialized children are detached. Scene and asset references remain canonical borrowed inputs and must not be modified. Use only on the owner thread and do not retain across reload.

## Exceptions

**Exception `T:System.ArgumentException`:** The target or property is not readable in this workspace.
