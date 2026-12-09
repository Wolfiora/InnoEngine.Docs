---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2fe1964bc8663d1a67cf3dc25cb839476a5e93c522c75cd29423e4283d388a0d
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorContext.SaveLayoutIfChanged
title: EditorContext.SaveLayoutIfChanged
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: ac9e57639dff25e200c6a71a80e8141bbe2834f8e4b365cc4df7c44f1b4823d0
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Returns

`true` when a changed document was written.

## Exceptions

**Exception `T:System.IO.IOException`:** Thrown when the layout document cannot be written atomically.

**Exception `T:System.UnauthorizedAccessException`:** Thrown when the layout document is inaccessible.
