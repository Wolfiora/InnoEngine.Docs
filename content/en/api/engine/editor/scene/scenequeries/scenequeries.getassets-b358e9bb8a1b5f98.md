---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b358e9bb8a1b5f98296b19ae1686fd3d117b342630ec09ed103f2554c9b3d6ba
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneQueries.GetAssets(System.Int32,System.Int32)
title: SceneQueries.GetAssets
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: d0b34e4d74a9afcac68506b510b372547ec77e8e0ae520c2622f98611409fdf7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `offset`:** Non-negative number of assets to skip.

**Parameter `count`:** Maximum page size, from one through one thousand.

## Returns

Owned asset identities with property reference tokens and, for live scene assets, a separate opening target. Directories, uncataloged sources and types outside the current type generation are omitted.
