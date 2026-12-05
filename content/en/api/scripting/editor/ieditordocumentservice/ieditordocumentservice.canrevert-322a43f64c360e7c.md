---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.322a43f64c360e7c0fd385883e800041e3ceedb23c187c0306194ded60f342e3
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.IEditorDocumentService.CanRevert(System.Guid)
title: IEditorDocumentService.CanRevert
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 706b6deea8b8b38904826d0f2fdd8596296656dad03c367d505dd618294231ec
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `documentID`:** The document owned by this workspace; checking never opens or changes it.

## Returns

False for a closed document, an unavailable provider or unsupported restoration.
