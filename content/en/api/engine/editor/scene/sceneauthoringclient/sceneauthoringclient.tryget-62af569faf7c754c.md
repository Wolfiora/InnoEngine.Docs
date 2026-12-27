---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.62af569faf7c754c572491095405fff2dd6fdd62be2c80be837f013091172223
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneAuthoringClient.TryGet``1(``0@)
title: SceneAuthoringClient.TryGet
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: c73978919bf76817623279952184fbddf50d7efc1bf219e65372c3d105a4ccd4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TModule`:** The requested module type or capability interface.

## Parameters

**Parameter `module`:** Receives the live module when available; otherwise `null`.

## Returns

Whether a module was found in the current generation.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The match is ambiguous or starting the requested module would create a dependency cycle.
