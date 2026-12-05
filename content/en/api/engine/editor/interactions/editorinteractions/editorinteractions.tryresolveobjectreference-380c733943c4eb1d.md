---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.380c733943c4eb1d67a5bf84d277169ca3d3f58d1aa097090a291a3e9a259ca0
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorInteractions.TryResolveObjectReference(System.Int32,System.Int32,System.Guid,Inno.Editor.Interactions.EditorObjectReference@)
title: EditorInteractions.TryResolveObjectReference
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 86de3129879b374f9a49b1f0b25203a36d1c9eaecbfe3ff447f215b5a78d1dc0
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `domain`:** The process-local domain number captured by this session's query.

**Parameter `runtimeID`:** The exact generation-safe runtime address.

**Parameter `persistentID`:** The captured persistent identity, checked against the resolved object.

**Parameter `reference`:** Receives a validated neutral reference, or default when unavailable.

## Returns

True only for the same live object in this Editor's current domain set.

## Remarks

Call on the active Editor owner thread after validating the transport session. No target instance escapes this operation.
