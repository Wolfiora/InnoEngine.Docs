---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5ee46f6943dc7cd8ac6b0de6d13af93626088763b10a3a036982db210461240b
symbol: engine:Inno.Editor.Application:M:Inno.Editor.Application.EditorRenderingHostService.TryGetTextureArtifact(Inno.Rendering.Assets.RenderTextureArtifactReference,System.Int32,System.Int32,Inno.Editor.Rendering.EditorPreviewHandle@)
title: EditorRenderingHostService.TryGetTextureArtifact
kind: api
owners:
- Inno.Editor.Application
apiSurface: source-clr
sourceFingerprint: 581ce77dd6a03089f93f0fd2690acfb35e0692bc16cc9b97bae7b90353b206cb
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `texture`:** Stable named texture artifact reference to prewarm and resolve.

**Parameter `pixelWidth`:** Positive source width recorded in the returned handle.

**Parameter `pixelHeight`:** Positive source height recorded in the returned handle.

**Parameter `handle`:** Receives a current-device-generation preview handle when the artifact is resident.

## Returns

`true` when a preview is immediately available.
