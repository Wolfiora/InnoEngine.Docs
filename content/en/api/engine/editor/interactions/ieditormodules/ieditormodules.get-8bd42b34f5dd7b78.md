---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8bd42b34f5dd7b78f14a802eb64c1b7edbae75f1fe371ed3404e77e30b1bef15
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorModules.Get``1
title: IEditorModules.Get
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 3db7e63139ccc52b9c5f0630100b11fe413c042175e6670b56806e99b7382851
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TModule`:** The requested module type or capability interface.

## Returns

The live module. Values retrieved during start may be cached until stop.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The match is missing or ambiguous, or starting it would create a dependency cycle.
