---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e9eb368c302216ed9520e95cd12c323288022a3f60438edd4e7920f0366a6c12
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorTextDocumentProvider.CreateEdit(Inno.Editor.Core.EditorTextSnapshot,System.String)
title: IEditorTextDocumentProvider.CreateEdit
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: f218a0a81345b6771eeff9f0f7d44cb69a4d54842747e1be0fddee43d9d0b3cf
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `snapshot`:** The document and expected revision from the original read.

**Parameter `text`:** The candidate replacement text.

## Returns

The action request, or null when the document no longer accepts edits.
