---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.560b0dfe92e217620f2ef35a25ce039bc7b50f45e9ab439b4782fbba0532f774
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorTextLanguageAttribute.#ctor(System.String,System.String)
title: EditorTextLanguageAttribute.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 5448f652b80ef089d7aefd48d5e7ebff09667c8264a99f17391b1c857abd0cc6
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
