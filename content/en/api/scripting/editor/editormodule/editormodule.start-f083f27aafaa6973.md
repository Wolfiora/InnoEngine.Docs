---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f083f27aafaa69731415c09f22a19acc50e736401a1cc4fa214314c23eb0c56b
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorModule.Start(InnoEditor.Interactions.EditorContext)
title: EditorModule.Start
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: c53ad23f1b0e7e1b5167cdb6538f610ab49135959e2cb174b7fecd9fa4fcef5c
apiScope: Editor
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
