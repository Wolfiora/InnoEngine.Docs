---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6392c7cf60972d6bcef431dc54978f1418552e09139887d01e7a151b0f77e2c9
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorPanelContent.AddAssetReference``1(System.String,System.String,System.Action{System.String},System.Nullable{InnoEngine.Assets.AssetPath})
title: EditorPanelContent.AddAssetReference
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 60c4d9ff8b66f8233b11ac9db92b054e4077d6892bdb8567f9309a614b30543c
apiScope: Editor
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
