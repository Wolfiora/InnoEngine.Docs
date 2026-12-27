---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9378312cc06f0ab8bbd130ff38f0a58e9fff28f224c5a16358d7abd549e2ea5a
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorQueryRequest.#ctor(System.String,System.Collections.Generic.IReadOnlyList{InnoEditor.Interactions.EditorObjectReference},System.String,System.Int32,System.Int32,System.Nullable{System.Guid})
title: EditorQueryRequest.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 6aa733576fb9a517fa3b096555a2ef365784b60a524bb0911f2c6fb0a1575ba5
apiScope: Editor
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
