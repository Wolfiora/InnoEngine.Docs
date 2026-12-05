---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c2b6392a63dd981a4209145adbbe9d69df7b67226baee1f79a392cc29e13a48e
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorActionRequest.#ctor(System.String,System.Collections.Generic.IReadOnlyList{Inno.Editor.Interactions.EditorObjectReference},System.String,System.Guid)
title: EditorActionRequest.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 3b2506bfa94fce4fd77336503e8f283bb55c26c8c269880c68707caea853a20e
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
