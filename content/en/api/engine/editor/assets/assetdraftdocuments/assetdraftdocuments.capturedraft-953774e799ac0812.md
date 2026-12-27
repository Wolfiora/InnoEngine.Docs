---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.953774e799ac081213b77a4be7f2408e92054ac49749698891abb70830d86e6f
symbol: engine:Inno.Editor.Assets:M:Inno.Editor.Assets.AssetDraftDocuments`1.CaptureDraft(System.Guid)
title: AssetDraftDocuments<TAsset>.CaptureDraft
kind: api
owners:
- Inno.Editor.Assets
apiSurface: source-clr
sourceFingerprint: c2b5c3d2bfd1b38bb87e0bc1180af0105aa4a7fa158c8da0502f9bb09d31c8e2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `assetID`:** Persistent source identity.

## Returns

A caller-owned assignment invalidated by edits, history transitions or closing the document.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The source is not open in this provider.
