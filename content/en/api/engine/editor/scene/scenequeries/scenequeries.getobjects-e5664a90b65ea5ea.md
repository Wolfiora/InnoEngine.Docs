---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e5664a90b65ea5eaf31b1c8c5dddac286a46ad6d27bffeddad2ab11e814c2795
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneQueries.GetObjects(Inno.Editor.Interactions.EditorObjectReference,System.Int32,System.Int32)
title: SceneQueries.GetObjects
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: bf5c2e5326c7131ef2d409ef05a70bb22dfa3764025019a208f9e7f66c89792f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `scene`:** Exact reference to a currently presented scene.

**Parameter `offset`:** Non-negative number of objects to skip.

**Parameter `count`:** Maximum page size, from one through one thousand.

## Returns

An owned page whose parent references describe hierarchy without recursive expansion.
