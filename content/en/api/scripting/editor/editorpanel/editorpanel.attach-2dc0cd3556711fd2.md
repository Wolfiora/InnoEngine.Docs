---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2dc0cd3556711fd2a21be2f558233039e9a0a24c073d2362e52b439f44693cae
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorPanel.Attach(InnoEditor.Interactions.EditorContext)
title: EditorPanel.Attach
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: ea0db2dce90342be5c8d0cb26a40fc1a8092c6aa779b2684bcc03b4eb2609d16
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

**Exception `T:System.InvalidOperationException`:** Thrown when the panel is already attached.
