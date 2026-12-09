---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a1aa23a4e7fc721bcd3223d0f828e431fa824dd2629a58c70d2c65a0b41672cf
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorInteractionHost.TryGetModule``1(``0@)
title: IEditorInteractionHost.TryGetModule
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 6915dc7b50c24cd3eb19a1eb06019bb3a75c1a944498cf9faaa35ec4085f0862
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TModule`:** The feature module type or an interface implemented by a started module; host services are not searched.

## Parameters

**Parameter `module`:** The started, non-quarantined module, or null when unavailable.

## Returns

True when the active generation supplies the requested module.

## Remarks

Do not retain the result across callbacks or generation changes. Candidate modules are never exposed.
