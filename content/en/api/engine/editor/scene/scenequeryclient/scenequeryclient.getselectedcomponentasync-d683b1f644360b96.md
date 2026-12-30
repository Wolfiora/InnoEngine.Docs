---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d683b1f644360b968a1f207c9989b267f31a0a21c2ace46507e46b538f77c930
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneQueryClient.GetSelectedComponentAsync``1(System.Threading.CancellationToken)
title: SceneQueryClient.GetSelectedComponentAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 12b3398344094c91a7865d7a6510441927628176379e2ffdea851cc215fa8db8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `T`:** Component declaration registered in the current authoring generation.

## Parameters

**Parameter `cancellationToken`:** Cancels this wait. An admitted read still drains on its original connection.

## Returns

An exact selection sample. Missing, ambiguous and retired targets fail the request.
