---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9f4d465de0c6512cf848cb349dd4f5b12f07e6a563fcbff698d8b7c9c4d79e8e
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorPanelContent.AddAssetReference``1(System.String,System.String,System.Action{System.String},System.Nullable{Inno.Assets.AssetPath})
title: EditorPanelContent.AddAssetReference
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 5fe380651354c96a52b44a8369c83d4f4efb923c4e36a42fa07692486a503dfc
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TAsset`:** The declared asset type accepted by the field.

## Parameters

**Parameter `label`:** The field's caption.

**Parameter `token`:** The current `asset/{persistentID}/{typeID}` reference, or `null`.

**Parameter `changed`:** Receives the selected reference, or `null` when cleared, on the Editor owner thread during this visible interval.

**Parameter `owner`:** The source holding the reference. Omit this for the view's default scope.
