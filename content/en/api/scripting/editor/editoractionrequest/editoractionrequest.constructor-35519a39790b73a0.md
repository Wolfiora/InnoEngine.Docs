---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.35519a39790b73a0f89a8ac48920f4e916e2195eef0230d0334b28f476a88663
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorActionRequest.#ctor(System.String,System.String,System.String,System.Collections.Generic.IReadOnlyList{InnoEditor.Interactions.EditorObjectReference},System.String,System.Guid)
title: EditorActionRequest.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 87d879a2288245b2b26c8465afbe677b128b5c88532d3554faa8c249bf148b83
apiScope: Editor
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
