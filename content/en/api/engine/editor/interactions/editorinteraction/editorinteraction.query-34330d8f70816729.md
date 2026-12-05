---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.34330d8f70816729367305fd715df0b2c322d69024e1dd22e89f3e5a64d74ba6
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorInteraction.Query(System.String,System.Object)
title: EditorInteraction.Query
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 4e8b7c179f7df28a41a08adff5555e00cd12c05aec38e2f5676c7ba72573a902
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `action`:** The stable action name.

**Parameter `argument`:** An optional action argument.

## Returns

Whether the action can execute and the explicit refusal reason shared with automation clients.

## Exceptions

**Exception `T:System.ArgumentException`:** Thrown when `action` is empty.
