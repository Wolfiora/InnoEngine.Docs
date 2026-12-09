---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ab0125584cdcde76a0e55c6530cabedf02c2008932cbce549a941df9381e6d1d
symbol: engine:Inno.Editor.Icons:M:Inno.Editor.Icons.EditorTypeIconCatalog.RegisterGlyph(System.String,Inno.Text.FontAsset,System.String)
title: EditorTypeIconCatalog.RegisterGlyph
kind: api
owners:
- Inno.Editor.Icons
apiSurface: source-clr
sourceFingerprint: 3ab99482f8f8b15e8289abf5d3d6475e1143b22798ce7c2bfd3f43e392e41c76
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** The globally unique namespaced icon ID outside the reserved inno namespace.

**Parameter `font`:** The imported authoring font asset. Only its persistent identity is retained.

**Parameter `text`:** The Unicode text selecting the glyph in the font.

## Exceptions

**Exception `T:System.ArgumentException`:** The icon ID or glyph text is invalid, or the font has no persistent authoring identity.

**Exception `T:System.InvalidOperationException`:** A different module owns the icon ID.

## Remarks

Use `M:Inno.Editor.Icons.EditorTypeIconCatalog.UnregisterGlyph(System.String)` to remove a glyph before its owning module stops.
