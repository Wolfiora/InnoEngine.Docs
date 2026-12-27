---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.95c085a9493446a1c616931f2e7c995b1a43b7eb0ef7f18c811e090b61a35d97
symbol: engine:Inno.Scene:M:Inno.Scene.SceneWorld.FindCommitted``1(Inno.Core.Identity.RuntimeIdentity)
title: SceneWorld.FindCommitted
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 1404947024cf1632480332a5579ff9014849cc1d9f74131442ceb5cc1951d03b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TObject`:** The required scene element type.

## Parameters

**Parameter `runtimeIdentity`:** The generation-safe identity captured in this session.

## Returns

The matching live element, or `null` for a stale, foreign or uncommitted identity.

## Remarks

Call on the owning session thread. Read and copy any required fields in the current session phase. The returned element is live and its fields are not a frame snapshot.
