---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.be7ff7f6d6e988cdbfd16e1971190839086730ab382982828eb7ee7b19fec59d
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.IEditorQueries.GetDiagnostics(System.Int32,System.Int32)
title: IEditorQueries.GetDiagnostics
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 195fa8e234bd2a06f777be7d448112b8598cab0917be6eac8b76af2436565186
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
