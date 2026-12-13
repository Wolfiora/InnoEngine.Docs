---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.79bfd850c1ae18df23dc0a92143804463f9735e60fdacb157302eeb2c3d3943a
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSession.InspectObject(System.Guid,System.ReadOnlyMemory{System.Byte})
title: ScriptExecutionSession.InspectObject
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 61f7514d424a2c28907072199894792db400f2a693f889bf052dc09e4451ea2d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** The object's persistent identity in the active world.

**Parameter `changes`:** Encoded property changes, or empty memory to capture current properties.

## Returns

Detached property bytes for a read, or empty memory for a committed edit.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The world is unavailable or rejected the request.
