---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f95f5d00eb0ba42a61dab3f0170098bce3bb7267f9bd172c4ff144969814a289
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorInteractions.CreateRequest(System.String,System.Object,System.Collections.Generic.IReadOnlyList{Inno.Editor.Interactions.EditorObjectReference},System.String)
title: EditorInteractions.CreateRequest
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 6ab851669ff6f93c09deaf85441525a4dbf5fc0a24d1a16b5f2990d1f137c4c9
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
