---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.eb6ad86fe4b098d554f0b54686da0257d2eede82e9e434912658961ea4d7203b
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorInteractionHost.TryResolveIdentity(Inno.Core.Identity.RuntimeIdentity,Inno.Core.Identity.IdentityObject@)
title: IEditorInteractionHost.TryResolveIdentity
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 1521803599b6e2e964b65c59bb0046697fa451c6f234af039dbaeb1dbb3d2e20
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `identity`:** Runtime identity captured from a live Editor target.

**Parameter `target`:** Receives the current live object, or `null` when its domain or generation is unavailable.

## Returns

`true` when the exact identity resolves in its owning domain.
