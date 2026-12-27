---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.46a669a0311a64b52933a443c9fb2eac78d57daf06b1b92976cfa6f5f9ce3d2c
symbol: engine:Inno.UI.Assets:M:Inno.UI.Assets.UIDocumentImportPipeline.ResolveFonts(Inno.UI.Assets.UIDocumentAnalysis,System.Func{Inno.Assets.AssetPath,Inno.Text.FontAsset})
title: UIDocumentImportPipeline.ResolveFonts
kind: api
owners:
- Inno.UI.Assets
apiSurface: source-clr
sourceFingerprint: 3041b0b6872dd531e352187e694a4b610a2a973dc5ada1de99629b7223aab2d3
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `analysis`:** The detached frontend result.

**Parameter `resolve`:** A resolver that can record dependencies with the current import or preview owner.

## Returns

The validated font identities in declaration order.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** A referenced font has no imported face.
