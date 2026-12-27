---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c0261250ec8d4d8f593cbe188c9ae04b0dc74f1b29fde808e12cd9c624455fc5
symbol: engine:Inno.Rendering.Assets:M:Inno.Rendering.Assets.RenderTargetArtifactPath.GetShaderPath(System.Guid,Inno.Rendering.GraphicsApi,Inno.Rendering.Assets.RenderShaderVariant)
title: RenderTargetArtifactPath.GetShaderPath
kind: api
owners:
- Inno.Rendering.Assets
apiSurface: source-clr
sourceFingerprint: 1091294c866fb56aa4108fe60f9db0442d1e9b88e6d082e8cc8ca67f51ba95d3
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `shaderID`:** The persistent shader asset identity.

**Parameter `backend`:** The graphics backend selected by the target Player.

**Parameter `variant`:** The canonical static keyword selection.

## Returns

A platform-neutral path beneath the runtime content root.

## Exceptions

**Exception `T:System.ArgumentException`:** Thrown when `shaderID` is empty.
