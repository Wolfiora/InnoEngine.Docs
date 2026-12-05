---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ed61fb70db19caa8ba1c6a2252128cac3af5d18b5a562fb52f86a11c3c72d2f7
symbol: scripting:Inno.Editor.Scene:M:InnoEditor.Scene.SceneEdits.DuplicateGameObjects(System.Collections.Generic.IReadOnlyList{InnoEngine.Scene.GameObject},System.String)
title: SceneEdits.DuplicateGameObjects
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: 9b970fcaa1cfdb6f092c62779bedbea99aa6c0a39421ca6259ebac35285c431a
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `sources`:** The GameObjects to duplicate.

**Parameter `historyName`:** The user-facing History name.

## Returns

The duplicate roots in source order.

## Remarks

References inside a duplicated subtree point at the duplicate; references outside it are preserved.
