---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7b19153ba866174ca5c840ea8682396736efdd865600bc337cafdf6966d7288d
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorQueryRequest.#ctor(System.String,System.Collections.Generic.IReadOnlyList{Inno.Editor.Interactions.EditorObjectReference},System.String,System.Int32,System.Int32,System.Nullable{System.Guid})
title: EditorQueryRequest.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 91be287f03a7940528afb68f1a07121e41ad29e6c8c4c2d8cab89d3d09c999af
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `query`:** The declared query identifier.

**Parameter `targets`:** Exact target references, at most one thousand; null means none.

**Parameter `argumentJson`:** The argument in Editor value JSON, or null when the query takes no argument.

**Parameter `offset`:** The non-negative number of entries to skip.

**Parameter `count`:** The page size, from one through one thousand.

**Parameter `expectedGeneration`:** Reject the request when the declaring catalog has been replaced.

## Exceptions

**Exception `T:System.ArgumentException`:** The identifier is blank, the argument exceeds one mebibyte or there are too many targets.

**Exception `T:System.ArgumentOutOfRangeException`:** The page is invalid.
