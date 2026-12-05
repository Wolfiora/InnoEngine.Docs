---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.754c81d35b6b24470580d9a274b181da5d322903e881c0cca945a6ddd477f289
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorQueries.GetDiagnosticsForType(System.Guid,System.Int32,System.Int32)
title: IEditorQueries.GetDiagnosticsForType
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 3800596b76f59d171520558bc6acc6d871abc57814a809050002e21a76794060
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
