---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.08f27850987ee02e2ac5413cb0fbf9dfaab1a73d1a8f4382b4f8e7366ecca975
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorQueries.GetDiagnostics(System.Int32,System.Int32)
title: IEditorQueries.GetDiagnostics
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: ce895dcd63fd648b6acd04b55390cdc1b7c4fb6cc32dba748b61964f39174de8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `offset`:** Number of individual diagnostics to skip; must be non-negative.

**Parameter `count`:** Maximum number of individual diagnostics to return; must be positive.

## Returns

Neutral diagnostics with their producer identities, without subscribing a sink or acknowledging errors.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The host did not supply a diagnostic source.
