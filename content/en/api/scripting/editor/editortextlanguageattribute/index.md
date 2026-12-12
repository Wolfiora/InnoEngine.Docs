---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7e1e5e4182fd0e4ed164511cfa52948ae7ca5f43af6035cb6a1f943dbd965b2a
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.EditorTextLanguageAttribute
title: EditorTextLanguageAttribute
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: e181693427b5596b3d578d04fcf525e4de5acdac2e4ffd7f10094ad711c036ee
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `languageID`:** The explicit identifier in text document snapshots.

**Parameter `displayName`:** The human-readable language name used in Editor presentation.

## Remarks

The attributed class implements `T:InnoEditor.Core.IEditorTextLanguage`, `T:InnoEditor.Core.IEditorTextSemanticLanguage`, or both. Derive from `T:InnoEditor.Interactions.EditorModule` and also declare `T:InnoEditor.Interactions.EditorModuleAttribute` only when the provider needs the Editor module lifecycle.
