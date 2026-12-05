---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b6cb287d7680d348c9395d0881c2e9df00c3e7480d76a5ff540646ed454de26d
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorActionResult.Pending(System.Threading.Tasks.Task{Inno.Editor.Interactions.EditorActionResult})
title: EditorActionResult.Pending
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: b66ebdf381f6441a8160b58fb95dfbeaaced08a7fc78a232a252237485706625
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `completion`:** The owner-thread task producing the final result; it must not produce another running result.

## Returns

A running result that transports wait on until `completion` finishes.
