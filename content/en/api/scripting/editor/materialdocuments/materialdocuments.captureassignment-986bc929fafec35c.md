---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.986bc929fafec35c53a9feffb71689aec03541f73cd74821826a93929e8fd501
symbol: scripting:Inno.Editor.Shaders:M:InnoEditor.Shaders.MaterialDocuments.CaptureAssignment(System.Guid,InnoEngine.Rendering.MaterialAsset,System.Guid)
title: MaterialDocuments.CaptureAssignment
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: editor-script
sourceFingerprint: 9d63415300a3d191f16762d0be54a6d54c501763705f81aa0b75e29092c9bc7f
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `assetID`:** Open source identity.

**Parameter `candidate`:** Borrowed edited value; referenced assets remain canonical read-only inputs.

**Parameter `revision`:** Revision observed before reading and editing this candidate.

## Returns

Independently owned data for `F:InnoEditor.Shaders.MaterialActionIDs.C_EDIT_DRAFT`. Capture does not publish or save.
