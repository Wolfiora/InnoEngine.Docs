---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.112af32e6cbc5837bb6e9629024a4ffca8ea96c8f54db4c21acc251848033482
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorModule.Update(Inno.Editor.Interactions.EditorContext)
title: EditorModule.Update
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: e4dfd5e3b52808381c5cb9a18ae78f1987824a85133385b4f7f26d77897dcee7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The shared editor context containing the current frame state.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `context` is `null`.

**Exception `T:System.ObjectDisposedException`:** Thrown after the module has been disposed.

**Exception `T:System.InvalidOperationException`:** Thrown when the module is not started.
