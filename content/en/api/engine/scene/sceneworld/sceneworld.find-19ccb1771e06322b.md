---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.19ccb1771e06322be58835ad9f043f037ca5dd6f537ceb984e6284fb1eba37ae
symbol: engine:Inno.Scene:M:Inno.Scene.SceneWorld.Find``1(System.Guid)
title: SceneWorld.Find
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: e88839ddc4e7c57060474b967e2d3028ba6dbac8a0ae9e00c907f105f638fbe1
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TObject`:** The required scene object contract.

## Parameters

**Parameter `persistentID`:** The persistent identity to resolve.

## Returns

The compatible registration, or `null` when this session has no matching registration.

## Remarks

Registration is also available during scene and prefab reconstruction. Use ```M:Inno.Scene.SceneWorld.FindCommitted``1(System.Guid)``` to limit gameplay observation to published scene members.
