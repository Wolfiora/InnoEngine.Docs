---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f2a859bd4ca708338fdd322e6c73ae2fa942a1b84e45857998fc1bc8d9d80fee
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorQueries.GetPanels(System.Int32,System.Int32)
title: IEditorQueries.GetPanels
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 39cdae2862a068418cea25aa9f43eba32e1dc93f50ce72a2cd6fc1ee714db6b3
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `offset`:** The non-negative number of declarations to skip.

**Parameter `count`:** The positive maximum number of declarations to return.

## Returns

Detached snapshots; a host without panel contributions returns an empty page.

## Exceptions

**Exception `T:System.ArgumentOutOfRangeException`:** The offset or count is invalid.
