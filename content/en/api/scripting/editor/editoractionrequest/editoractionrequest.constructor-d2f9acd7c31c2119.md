---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d2f9acd7c31c2119b1197cc79bca68be5b33058c79c2c1a165941e1d08755e54
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorActionRequest.#ctor(System.String,System.String,System.ReadOnlySpan{System.Byte},System.Collections.Generic.IReadOnlyList{InnoEditor.Interactions.EditorObjectReference},System.String,System.Guid)
title: EditorActionRequest.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 9cd2d947f6b7cba308981743ad77620c79c85808b5c4cdd7970eb3168adc29bb
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `action`:** The stable action identifier.

**Parameter `argumentContract`:** The exact argument contract from the action descriptor, or empty for no argument.

**Parameter `arguments`:** A Core Serialization root containing an argument member, or empty for no argument.

**Parameter `targets`:** Explicit ordered targets; the first is primary. Null means no targets.

**Parameter `area`:** The declared routing area, independent of current window focus.

**Parameter `expectedGeneration`:** A required catalog generation, or empty to resolve against the current generation.

## Exceptions

**Exception `T:System.ArgumentException`:** An identifier is empty, targets are invalid or repeated, or only one argument field is supplied.
