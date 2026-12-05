---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2cffe2245fd56a39a96c021ebcfd698b3ab45bace00650ee894cf4eb0afae3f3
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorQueries.GetDocuments(System.Int32,System.Int32)
title: IEditorQueries.GetDocuments
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: e6e33cc2927a321e485128b93daed7f41cb4b80c2f34f09bd059757ed2d8beed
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
