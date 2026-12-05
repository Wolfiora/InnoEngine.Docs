---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0a650c19c1fef468b24c63b706436d13d2749a16622abb62fb8986a63b5e964b
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorQueryRequest.#ctor(System.String,System.Collections.Generic.IReadOnlyList{Inno.Editor.Interactions.EditorObjectReference},System.String,System.Int32,System.Int32)
title: EditorQueryRequest.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: edae5352adfc290d5fd23ae91c8e35b78b56c59ea17bade9b5cc21177039cdb3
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

## Exceptions

**Exception `T:System.ArgumentException`:** The identifier is blank, the argument exceeds one mebibyte or there are too many targets.

**Exception `T:System.ArgumentOutOfRangeException`:** The page is invalid.
