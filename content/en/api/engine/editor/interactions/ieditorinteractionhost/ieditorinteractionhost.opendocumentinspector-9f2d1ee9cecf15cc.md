---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9f2d1ee9cecf15cc48b70a0d74f30782711b8972ac2008865112f26fb2911ec0
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorInteractionHost.OpenDocumentInspector(System.Type,Inno.Assets.AssetPath,System.Guid,System.Func{System.Boolean})
title: IEditorInteractionHost.OpenDocumentInspector
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 193bbb9bbc211222e017d898b855bc9696fec380acb6e9638fc89be49804efbb
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `targetType`:** The imported asset type used to resolve the Inspector registration.

**Parameter `path`:** The current source path of the selected asset.

**Parameter `assetID`:** The persistent source asset identity.

**Parameter `isCurrent`:** Whether the presentation still owns this selection interval.

## Returns

The host-owned content with its editable document identity, or an empty identity for a read-only asset. Returns null when the standard Inspector should be used.
