---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.286519b5570de206bdb71e2ea05c2d058f4f05137792c1907d8f055bdce276a9
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorActionRequest.#ctor(System.String,System.Collections.Generic.IReadOnlyList{InnoEditor.Interactions.EditorObjectReference},System.String,System.Guid)
title: EditorActionRequest.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 6e9e96fab685f60e937cb6b606148fd538af8dcaf863a843f95140962977ef5b
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `action`:** The stable action identifier.

**Parameter `targets`:** Explicit ordered targets; the first is primary. Null means no targets.

**Parameter `area`:** The declared routing area, independent of current window focus.

**Parameter `expectedGeneration`:** A required catalog generation, or empty to resolve against the current generation.
