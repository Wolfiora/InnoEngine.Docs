---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d455860228bcbd27a503a8ccfc82c949968d80abaf49505fddefdfb07aabeb2b
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorActionClient.BeginEdit(System.String,System.Boolean)
title: EditorActionClient.BeginEdit
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 60a66f9bb9ac44b8ab2a1ca7e8bff03595585a0e2005da7a7e97cb15c51f68f3
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `name`:** The single Undo entry name published on commit.

**Parameter `allowPreview`:** Allow a single deferred action to replace its previous preview. Leave disabled for ordered batches.

## Returns

A Running result with operationID, or a rejection without changing history.
