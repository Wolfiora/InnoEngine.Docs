---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.429c92af4308f63bad165ec569ee7ee136fede452cffc385e67dc75486b2a092
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorDocumentService.CanRevert(System.Guid)
title: IEditorDocumentService.CanRevert
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 0b15cd7d4ab6dd96c9cc1d88c2129aa41b2328b5c19e7008838cbaf3ba4292b0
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
