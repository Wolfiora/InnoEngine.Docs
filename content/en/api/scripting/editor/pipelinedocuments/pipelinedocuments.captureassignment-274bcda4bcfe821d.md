---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.274bcda4bcfe821d18864d28bb8a3b6e1b00d8026f9528b31771f31ea7b17b37
symbol: scripting:Inno.Editor.Rendering:M:InnoEditor.Rendering.PipelineDocuments.CaptureAssignment(System.Guid,InnoEngine.Rendering.RenderPipelineAsset,System.Guid)
title: PipelineDocuments.CaptureAssignment
kind: api
owners:
- Inno.Editor.Rendering
apiSurface: editor-script
sourceFingerprint: 1b0fd3c66dc5bb701da1066f3f377ba6b87ac94155e143d75621e55fe7da257d
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `assetID`:** Open source identity.

**Parameter `candidate`:** Borrowed edited value, including neutral extension settings and canonical read-only asset references.

**Parameter `revision`:** Revision observed before reading and editing this candidate.

## Returns

Independently owned data for `F:InnoEditor.Rendering.PipelineActionIDs.EDIT_DRAFT`. Capture does not publish or save.
