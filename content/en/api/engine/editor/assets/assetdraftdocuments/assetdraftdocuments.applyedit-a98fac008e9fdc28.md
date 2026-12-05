---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a98fac008e9fdc28d65e2a074caeff4562d67ed5912940e3350fcae7f61d7b6f
symbol: engine:Inno.Editor.Assets:M:Inno.Editor.Assets.AssetDraftDocuments`1.ApplyEdit(Inno.Editor.Assets.AssetDraftEdit,System.String,System.Threading.CancellationToken)
title: AssetDraftDocuments<TAsset>.ApplyEdit
kind: api
owners:
- Inno.Editor.Assets
apiSurface: source-clr
sourceFingerprint: 0eb99acffd903ea38414399571b3898a1c7f1a19cb457cbd6ffb16bbc769494a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `edit`:** Copied candidates for currently open sources of this native type.

**Parameter `mergeKey`:** The caller-owned continuous edit boundary, or null for a discrete action.

**Parameter `cancellationToken`:** Checked before decoding each candidate and before each publication step.

## Returns

Success or an explicit input, ownership, availability or revision rejection. Decoder and history failures propagate to the action's diagnostic boundary; no source files are saved by this method.
