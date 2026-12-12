---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5ee46f6943dc7cd8ac6b0de6d13af93626088763b10a3a036982db210461240b
symbol: engine:Inno.Editor.Application:M:Inno.Editor.Application.EditorRenderingHostService.TryGetTextureArtifact(Inno.Rendering.Assets.RenderTextureArtifactReference,System.Int32,System.Int32,Inno.Editor.Rendering.EditorPreviewHandle@)
title: EditorRenderingHostService.TryGetTextureArtifact
kind: api
owners:
- Inno.Editor.Application
apiSurface: source-clr
sourceFingerprint: bc8716f5336b07efa9dd1902345176d5e0c7a99205ecc5ba339cad109663aaf2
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
