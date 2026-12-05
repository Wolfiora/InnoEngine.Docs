---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.03cb290e22787713b0e3f304bc1f92e1630e9e76eba524c8d7d18b8dfa9389d8
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorInteractions.GetDocuments(System.Int32,System.Int32)
title: EditorInteractions.GetDocuments
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: b1ba7260a3c8011b69396fb8d8c50098c70698d5398f7910a335542ae7e925d4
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
