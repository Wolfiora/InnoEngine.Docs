---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c635fefecac655f55f2096b59144a5f5ae6e805f70e4b64a88d5e5d321bf1c14
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorQueryRequest.#ctor(System.String,System.Collections.Generic.IReadOnlyList{InnoEditor.Interactions.EditorObjectReference},System.String,System.Int32,System.Int32)
title: EditorQueryRequest.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: fec8ad12b37ca87da0bbee8c5ce7dada0ff83cf0c6b775b9893d165e45dbce59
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

## Exceptions

**Exception `T:System.ArgumentException`:** The identifier is blank, the argument exceeds one mebibyte or there are too many targets.

**Exception `T:System.ArgumentOutOfRangeException`:** The page is invalid.
