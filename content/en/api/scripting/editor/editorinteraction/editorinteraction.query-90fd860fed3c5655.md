---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.90fd860fed3c5655f92a650cb077f2e6eb8674fa13f0a3a8aaeec0de38aea15a
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorInteraction.Query(System.String,System.Object)
title: EditorInteraction.Query
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 26af067d098bb95e618c6780949e87c03b4971d902c2672ea98a1239dddd9a9c
apiScope: Editor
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
