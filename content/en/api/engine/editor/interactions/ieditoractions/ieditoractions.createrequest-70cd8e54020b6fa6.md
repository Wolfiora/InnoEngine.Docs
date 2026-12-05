---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.70cd8e54020b6fa6f6493e78f270072d7f0f6e7f4e76b09b0cd29fd0a906a864
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorActions.CreateRequest(System.String,System.Object,System.Collections.Generic.IReadOnlyList{Inno.Editor.Interactions.EditorObjectReference},System.String)
title: IEditorActions.CreateRequest
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: a69e9402abff3b74da3bdb2fda62bab32d6de42be05ac5633f2bffa2083489a0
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
