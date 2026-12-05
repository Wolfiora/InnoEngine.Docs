---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8aa816c217d18dd97a5fb1b3ea2fa73c3593f3775387d706b0d5f962c92ae13f
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorActionRequest.#ctor(System.String,System.String,System.ReadOnlySpan{System.Byte},System.Collections.Generic.IReadOnlyList{Inno.Editor.Interactions.EditorObjectReference},System.String,System.Guid)
title: EditorActionRequest.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 90dd1ac198b2061c966e07b2a77e875f971da77ddfa2ed513fe3b822946ea3df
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
