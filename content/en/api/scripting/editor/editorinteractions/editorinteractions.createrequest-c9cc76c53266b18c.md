---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c9cc76c53266b18ce20e231ff7c90c165ff42d55fee9a66f01136e97f1ca44af
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorInteractions.CreateRequest(System.String,System.Object,System.Collections.Generic.IReadOnlyList{InnoEditor.Interactions.EditorObjectReference},System.String)
title: EditorInteractions.CreateRequest
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: d17edba59258949ca9a214700b2b316775b01b01f358fe7d1e9fc9fa4864a7f8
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
