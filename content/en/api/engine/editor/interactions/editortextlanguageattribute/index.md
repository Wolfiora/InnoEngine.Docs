---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ba0f9f9ecba6ad0ce4a610d08a4e59a5934549e0f4068f32890b7eb7133093e8
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorTextLanguageAttribute
title: EditorTextLanguageAttribute
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 5328ffc7f12f00c4017197f3e8a31b0429be59d90da49bd81f4971fcc9fba0e5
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

The attributed class implements `T:Inno.Editor.Core.IEditorTextLanguage`, `T:Inno.Editor.Core.IEditorTextSemanticLanguage`, or both. Derive from `T:Inno.Editor.Interactions.EditorModule` and also declare `T:Inno.Editor.Interactions.EditorModuleAttribute` only when the provider needs the Editor module lifecycle.
