---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b3dbbaf682b11cd95555a8d3fe6b57cddc7eb56c7929eeb87c72193794807ead
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorTextLanguageAttribute.#ctor(System.String,System.String)
title: EditorTextLanguageAttribute.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 935109a8b9d946cfc2abda407ffe6207b4dc4f383bd2ff02c0f05d9ef3e2bcd0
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
