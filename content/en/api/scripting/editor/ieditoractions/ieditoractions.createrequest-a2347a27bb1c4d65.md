---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a2347a27bb1c4d65322c81ea764b987171654e2924ba6aa5e7f58080b40fef95
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.IEditorActions.CreateRequest(System.String,System.Object,System.Collections.Generic.IReadOnlyList{InnoEditor.Interactions.EditorObjectReference},System.String)
title: IEditorActions.CreateRequest
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: f154239a6226ccdf3a55eb953d6dfd253728ca5ff097ee3c42e9c5b3da05920f
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `action`:** The stable action identifier.

**Parameter `argument`:** A borrowed argument used only during this synchronous capture. Structured ISerializable arguments must have their exact declared concrete type and use registered Core property metadata.

**Parameter `targets`:** Explicit ordered targets, or null for a targetless request.

**Parameter `area`:** The explicit routing area.

## Returns

An independently owned request constrained to the captured catalog generation.

## Exceptions

**Exception `T:System.ArgumentException`:** The target or argument does not match one unambiguous action declaration.

**Exception `T:System.InvalidOperationException`:** The host lacks serialization, the declared value is unsupported, or the caller is not on the owner thread.
