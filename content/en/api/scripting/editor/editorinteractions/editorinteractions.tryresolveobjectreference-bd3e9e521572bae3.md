---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bd3e9e521572bae336cf7c3daa30d3fcca063fcbda62ef088bb7d47da4e7f7ee
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorInteractions.TryResolveObjectReference(System.Int32,System.Int32,System.Guid,InnoEditor.Interactions.EditorObjectReference@)
title: EditorInteractions.TryResolveObjectReference
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: cb7074953ea304c07215d89d297a4f693987bb7e09c1d9a27a7b5d4a5ce2d430
apiScope: Editor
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
