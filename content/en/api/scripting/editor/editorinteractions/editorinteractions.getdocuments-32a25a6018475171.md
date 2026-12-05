---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.32a25a6018475171218b2be65a2566870331de496589cf4bc6e4a59597186800
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorInteractions.GetDocuments(System.Int32,System.Int32)
title: EditorInteractions.GetDocuments
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 771b5512bdb34aa1ec9e852cf6209906c47b3ec6edc1d861c3d542cb58e1af06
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
