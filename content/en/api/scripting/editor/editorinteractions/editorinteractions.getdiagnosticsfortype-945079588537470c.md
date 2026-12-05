---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.945079588537470c52baab32ff0a80039f2df69a9ad04fef60585c686b3074d8
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorInteractions.GetDiagnosticsForType(System.Guid,System.Int32,System.Int32)
title: EditorInteractions.GetDiagnosticsForType
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 84a8b840f5f0c7404b656cb9c4e021e4b6643b0017fa032d3c6328ff759f4920
apiScope: Editor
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
