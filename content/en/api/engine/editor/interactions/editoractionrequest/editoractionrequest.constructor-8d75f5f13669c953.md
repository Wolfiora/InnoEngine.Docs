---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8d75f5f13669c953d469c2ff25be71ad996ba8fec97a1d147b803dc76a2aa09a
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorActionRequest.#ctor(System.String,System.String,System.String,System.Collections.Generic.IReadOnlyList{Inno.Editor.Interactions.EditorObjectReference},System.String,System.Guid)
title: EditorActionRequest.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 97b412a4d4a50e2bcdfff74383eb724260b7bda9566f998e9879a90f967e4a5c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `action`:** The stable action identifier.

**Parameter `argumentContract`:** Exact contract from the current action descriptor; arbitrary CLR type activation is not supported.

**Parameter `argumentJson`:** A JSON argument value, bounded to 1,048,576 characters and 64 nesting levels. Byte arrays use Base64 strings; enums use declared names and TypeRef values use stable GUIDs. Unknown or repeated object members are rejected.

**Parameter `targets`:** Explicit ordered identities, copied without retaining domain objects.

**Parameter `area`:** Explicit routing area, independent of window focus.

**Parameter `expectedGeneration`:** Required catalog generation, or empty for current-generation resolution.

## Exceptions

**Exception `T:System.ArgumentException`:** An identifier or payload is empty, the payload is oversized, or targets are invalid or repeated.

## Remarks

Construction is thread-independent and does not instantiate plugin types. Query and execution decode on the workspace owner thread and report invalid arguments without performing the action or creating History.
