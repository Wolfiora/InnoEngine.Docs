---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8bd42b34f5dd7b78f14a802eb64c1b7edbae75f1fe371ed3404e77e30b1bef15
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorModules.Get``1
title: IEditorModules.Get
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: f9abb6053d858be88dd0e8b66a247afcb42e665b28b197e55d50362cbea2b69e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TModule`:** The requested module type or capability interface.

## Returns

The live module. Use it within the current callback.

## Exceptions

**Exception `T:System.InvalidOperationException`:** No available module implements the requested type.
