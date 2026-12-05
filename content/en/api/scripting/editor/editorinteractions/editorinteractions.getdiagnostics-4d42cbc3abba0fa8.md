---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4d42cbc3abba0fa8fc1d20ddb0910a2b99a989c9f66068811683501364fea4ba
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorInteractions.GetDiagnostics(System.Int32,System.Int32)
title: EditorInteractions.GetDiagnostics
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 3a912a2f28717ff4b405201b8d2a28e96dcf698751138099eade6da435369f50
apiScope: Editor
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
