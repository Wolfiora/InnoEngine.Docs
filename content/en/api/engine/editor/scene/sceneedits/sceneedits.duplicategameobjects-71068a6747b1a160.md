---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.71068a6747b1a160be1ee8d8c6c3bcd8c54ebfbc1f9a5046f6f3d11b503cee2b
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.DuplicateGameObjects(System.Collections.Generic.IReadOnlyList{Inno.Scene.GameObject},System.String)
title: SceneEdits.DuplicateGameObjects
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 22c82ef67f79554bb59509463df986df2c71bbba9ead0894b5707c4427ca15f2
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
