---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c9ad149435018e3867d7ec5cd551464ab0d0c4a781387d6880a050b0abcd5137
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.Renderer.TryActivateDefaultPipeline(Inno.Rendering.Assets.RenderPipelineAsset)
title: Renderer.TryActivateDefaultPipeline
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: 02e51e1a7ffb54bd9630601f83f77a6126c88d14dbf2b2dde1a4a330b708141a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `pipelineAsset`:** Candidate project default pipeline asset.

## Returns

`true` when a usable generation exists for the candidate.

## Exceptions

**Exception `T:System.InvalidOperationException`:** Thrown during an open graphics frame, during retirement, or after generation cleanup faults the owner.
