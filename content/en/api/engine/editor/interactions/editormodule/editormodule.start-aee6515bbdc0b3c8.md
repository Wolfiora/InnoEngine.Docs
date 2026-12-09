---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.aee6515bbdc0b3c838129136c33075c3617d8f031488981eda6e1d6fa201d444
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorModule.Start(Inno.Editor.Interactions.EditorContext)
title: EditorModule.Start
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: aa6c5393398b1d0d24c0b96fe3bfc9e591aaa69095a17d9dbf6199ed0d3cca60
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The shared editor context for the active runtime.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `context` is `null`.

**Exception `T:System.ObjectDisposedException`:** Thrown after the module has been disposed.

**Exception `T:System.InvalidOperationException`:** Thrown when the module is already started.
