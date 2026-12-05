---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.364f1d1cf4e483b644db64270c4670723b87b4ceeff56b024f52197a8896e74d
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.IEditorQueries.GetDiagnosticsForType(System.Guid,System.Int32,System.Int32)
title: IEditorQueries.GetDiagnosticsForType
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: a63727eeccfeb0b7b7179b2e1ac355a2ab22a40dd02252ed12bba2ad8737f586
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
