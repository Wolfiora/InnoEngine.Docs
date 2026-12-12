---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.59938e9c4933f023647eff874554ac7697d306135d38797b7c63f9b01a1c8658
symbol: engine:Inno.Editor.Assets:M:Inno.Editor.Assets.AssetTextDocuments.CreateEdit(Inno.Editor.Core.EditorTextSnapshot,System.String)
title: AssetTextDocuments.CreateEdit
kind: api
owners:
- Inno.Editor.Assets
apiSurface: source-clr
sourceFingerprint: b917f49a3c11b4cb26a2ac384cebf5e17de3f69d1f5b48f84eb771a4fc98e359
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `snapshot`:** The document and expected revision from the original read.

**Parameter `text`:** The candidate replacement text.

## Returns

The action request, or null when the document no longer accepts edits.
