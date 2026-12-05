---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9f3089d0f11defc863175e4076941430835493e24a72bb6d49f5d29cd0c5422c
symbol: engine:Inno.Editor.Shaders:M:Inno.Editor.Shaders.MaterialDocuments.CaptureAssignment(System.Guid,Inno.Rendering.Assets.MaterialAsset,System.Guid)
title: MaterialDocuments.CaptureAssignment
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: 206be7209658988e7d575c8da745e7c03362f364fcbe78b77019fcfdf492cad4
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

Independently owned data for `F:Inno.Editor.Shaders.MaterialActionIDs.C_EDIT_DRAFT`. Capture does not publish or save.
