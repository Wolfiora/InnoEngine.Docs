---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.937afda2b44c5d8c0c307c0001dc568827dcc330ac40266387dccf7256ab515b
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorInteractions.GetDiagnosticsForType(System.Guid,System.Int32,System.Int32)
title: EditorInteractions.GetDiagnosticsForType
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 106f43e95924a9d9ba4c15eaa5c389a7b0a6df80e69f35537dc4dffe94d571ee
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `typeID`:** The Missing component or system's stable type identity.

**Parameter `offset`:** The non-negative number of matching diagnostics to skip.

**Parameter `count`:** The positive maximum number of matching diagnostics to return.

## Returns

Detached diagnostics with the same publication IDs returned by the unfiltered query.

## Exceptions

**Exception `T:System.ArgumentException`:** The type identity is empty.

**Exception `T:System.ArgumentOutOfRangeException`:** The page is invalid.

**Exception `T:System.InvalidOperationException`:** The host has no diagnostic source or this is not its owner thread.
