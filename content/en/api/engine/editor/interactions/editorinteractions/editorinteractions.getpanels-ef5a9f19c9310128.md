---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ef5a9f19c93101289cd9287c5862a213a727b51203d6e2ca77e143deff5674bb
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorInteractions.GetPanels(System.Int32,System.Int32)
title: EditorInteractions.GetPanels
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: d6cc1b19d50a185aa1033e892495d2b3e2c5f164e618c270babbfcf7512f343b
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
