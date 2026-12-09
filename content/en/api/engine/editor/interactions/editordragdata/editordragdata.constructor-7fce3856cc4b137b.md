---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7fce3856cc4b137b41f7071bdf24c9784572b6951c195b21a223b2f1708843e5
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorDragData.#ctor(Inno.Core.Identity.IdentityObject,System.String,System.Collections.Generic.IReadOnlyList{Inno.Editor.Interactions.EditorObjectReference})
title: EditorDragData.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 746693c3b58ae01f2b201f860a6225f1b317bded74a3c62c4b0ab936d690106c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `source`:** The primary registered source object.

**Parameter `label`:** The human-readable drag preview label.

**Parameter `targets`:** Additional drag context as generation-safe target references.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The source or target collection is null.

**Exception `T:System.InvalidOperationException`:** The primary source is not registered.
