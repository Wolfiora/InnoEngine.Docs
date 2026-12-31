---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.aa896d6e254cbcbb38f948ae3db277c71db015c97d9cdc094ddea7cc81ed90fc
symbol: engine:Inno.Editor.Shaders:M:Inno.Editor.Shaders.EditorShaderDocuments.Prepare(Inno.Editor.Rendering.EditorDocumentView,Inno.Extensibility.Types.TypeCatalog,Inno.Core.Serialization.SerializationRegistry,Inno.Core.Serialization.SerializationContext,Inno.Core.Diagnostics.IDiagnosticReporter,System.ValueTuple{System.Int32,System.Int32})
title: EditorShaderDocuments.Prepare
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: 0684805dd40a8a7a30bab7d70f563dda8812908513414e7f8f4c410d8f8d0cdf
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `document`:** The input request. On return the asset payload contains the result metadata.

**Parameter `types`:** Current worker catalog.

**Parameter `serialization`:** Current generation converters.

**Parameter `references`:** Asset references owned by this document operation.

**Parameter `diagnostics`:** Reporter for this isolated preview.

**Parameter `size`:** Physical target dimensions.

## Returns

The isolated preview layer.
