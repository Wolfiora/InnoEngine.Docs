---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3315422c6cbffdf1eed5e0fdeb472e44f2880212c9e2acd09054749daf0eeeb8
symbol: scripting:Inno.Scene:M:InnoEngine.Scene.World.FindCommitted``1(InnoEngine.Core.RuntimeIdentity)
title: World.FindCommitted
kind: api
owners:
- Inno.Scene
apiSurface: editor-script
sourceFingerprint: b67239f0a361727b936e5830c718b05eab44a09f510c5c7523bab4dde332f1f7
apiScope: Runtime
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
