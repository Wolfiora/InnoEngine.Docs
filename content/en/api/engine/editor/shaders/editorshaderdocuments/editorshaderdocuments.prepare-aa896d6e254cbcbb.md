---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.aa896d6e254cbcbb38f948ae3db277c71db015c97d9cdc094ddea7cc81ed90fc
symbol: engine:Inno.Editor.Shaders:M:Inno.Editor.Shaders.EditorShaderDocuments.Prepare(Inno.Editor.Rendering.EditorDocumentView,Inno.Extensibility.Types.TypeCatalog,Inno.Core.Serialization.SerializationRegistry,Inno.Core.Serialization.SerializationContext,Inno.Core.Diagnostics.IDiagnosticReporter,System.ValueTuple{System.Int32,System.Int32})
title: EditorShaderDocuments.Prepare
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: 3ba585ee40d9944b03d6e713252662600a9f7c1b2d091be87425027ca60ab25d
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

**Parameter `references`:** The worker world's asset reference context.

**Parameter `diagnostics`:** Reporter for this isolated preview.

**Parameter `size`:** Physical target dimensions.

## Returns

An isolated layer, or null for template-only requests.
