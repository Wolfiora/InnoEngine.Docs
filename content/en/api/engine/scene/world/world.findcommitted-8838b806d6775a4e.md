---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8838b806d6775a4e962ca4f3f1078582fb47fd2eb650c1eb1d649d958b46c44b
symbol: engine:Inno.Scene:M:Inno.Scene.World.FindCommitted``1(Inno.Core.Identity.RuntimeIdentity)
title: World.FindCommitted
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 4b43ca42b0841b2f0d62849b9ffb312ba5cd37c6a81f9a3211f0bb578f240d0a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TObject`:** The required scene element type.

## Parameters

**Parameter `runtimeIdentity`:** The live identity captured in this session.

## Returns

The matching element, or `null` for a stale, foreign or uncommitted identity.

## Remarks

Use within a session callback. Read any required fields in the current execution phase.
