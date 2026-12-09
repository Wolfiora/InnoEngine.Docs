---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6db0f53750bc13ee0440cd16254c661aaa8206c60cdaaf202bd4acc80947c667
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorInteractionHost.TryResolveObjectReference(System.Int32,System.Int32,System.Guid,Inno.Editor.Interactions.EditorObjectReference@)
title: IEditorInteractionHost.TryResolveObjectReference
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 3ac5f70ec415340ad73acbc14da880a95bd21ac1e87043c7c7f6200f6abc5f0e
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
