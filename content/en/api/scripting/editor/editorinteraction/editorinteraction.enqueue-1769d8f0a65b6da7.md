---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1769d8f0a65b6da7f698f40cbf79d5dc9540e4cf3af27e1717e05c6340083861
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorInteraction.Enqueue(System.String,System.Object)
title: EditorInteraction.Enqueue
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: f91850e74daa0bb5d782e44046a6847eb899de39da60d3d3b5ba109acc67d5f1
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `action`:** The stable action name.

**Parameter `argument`:** An optional borrowed argument copied during this call; the queue does not retain its instance.

## Exceptions

**Exception `T:System.ArgumentException`:** Thrown when `action` is empty.
