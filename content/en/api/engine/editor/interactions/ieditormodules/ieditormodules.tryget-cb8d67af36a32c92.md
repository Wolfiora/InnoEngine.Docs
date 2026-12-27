---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cb8d67af36a32c92fa65f599b25e3e3392bf3a487be3d9d318f2446bafb5f150
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorModules.TryGet``1(``0@)
title: IEditorModules.TryGet
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 74090d48a66c54b4e07f1182030816c82ffa5de0221b84f41520d611e140a15e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TModule`:** The requested module type or capability interface.

## Parameters

**Parameter `module`:** Receives the live module when available; otherwise `null`.

## Returns

Whether a module was found in the current generation.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The match is ambiguous or starting the requested module would create a dependency cycle.
