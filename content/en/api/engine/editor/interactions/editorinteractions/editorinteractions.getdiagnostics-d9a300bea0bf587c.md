---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d9a300bea0bf587c8f5799cfaa7d21fe1a9dd80a888d2735c6bd05b734cc5c9d
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorInteractions.GetDiagnostics(System.Int32,System.Int32)
title: EditorInteractions.GetDiagnostics
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 009305a69746c39bc04846801469984b6ff28cf7f44e363ca5c20dad2874a55f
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
