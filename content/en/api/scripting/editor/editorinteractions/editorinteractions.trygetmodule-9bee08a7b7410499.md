---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9bee08a7b7410499b6085838ff3715773758631aac60c28e2cfa3858f6399c73
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorInteractions.TryGetModule``1(``0@)
title: EditorInteractions.TryGetModule
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: c769f4656a7c7c09e681a895376677a3ef5dc607b2d8659b2a85deba9e636b41
apiScope: Editor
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
