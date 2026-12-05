---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5cc16c8bd8f666e1643087e59bb47935f7805110655c91b7d1332de5ce88a42d
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.IEditorQueries.GetDocuments(System.Int32,System.Int32)
title: IEditorQueries.GetDocuments
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: e4ca00a307ea8b5faeef24ba2c596d235ec8c4966cd833f117dd7db0c290b4d1
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `offset`:** Number of documents to skip; must be non-negative.

**Parameter `count`:** Maximum number of documents to return; must be positive.

## Returns

Independently owned document snapshots; reading does not open, save or close documents.
