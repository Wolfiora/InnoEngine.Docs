---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d17f9d6021436afe48dfea871be44eaa839b552c555a29fb5c230b1f5a08f054
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneAuthoringClient.Get``1
title: SceneAuthoringClient.Get
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 2df83d9afa7a924de9c2b4d2235c90c4f2c8a2007537131108ad8687d32423fd
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TModule`:** The requested module type or capability interface.

## Returns

The live module. Values retrieved during start may be cached until stop.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The match is missing or ambiguous, or starting it would create a dependency cycle.
