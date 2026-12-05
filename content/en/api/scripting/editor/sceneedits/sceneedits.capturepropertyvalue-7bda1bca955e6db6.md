---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7bda1bca955e6db64eb88519e12f200c1dc835b35510b0a8a9e21576283ed4b5
symbol: scripting:Inno.Editor.Scene:M:InnoEditor.Scene.SceneEdits.CapturePropertyValue(InnoEngine.Scene.EngineObject,System.String)
title: SceneEdits.CapturePropertyValue
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: 0ded97d5f46fa4787d5f54742ab2897d1ce6b913ff852ea3bde8c397f7f7bb62
apiScope: Editor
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
