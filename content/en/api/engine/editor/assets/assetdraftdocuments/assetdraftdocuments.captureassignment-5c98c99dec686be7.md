---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5c98c99dec686be7cbaf7ed748b14f4c21930624d6e41df657344fc6a8707fe3
symbol: engine:Inno.Editor.Assets:M:Inno.Editor.Assets.AssetDraftDocuments`1.CaptureAssignment(System.Guid,`0,System.Guid)
title: AssetDraftDocuments<TAsset>.CaptureAssignment
kind: api
owners:
- Inno.Editor.Assets
apiSurface: source-clr
sourceFingerprint: beed109a5beb2daa8378708b2d3de048a4848905a8243e52a1c33b5dd0923338
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `assetID`:** The open source owned by this provider.

**Parameter `candidate`:** Borrowed candidate to copy through the ordinary native source encoder.

**Parameter `revision`:** The draft revision observed before editing the candidate; execution rejects a later revision.

## Returns

An independently owned neutral assignment. Use on the workspace owner thread.
