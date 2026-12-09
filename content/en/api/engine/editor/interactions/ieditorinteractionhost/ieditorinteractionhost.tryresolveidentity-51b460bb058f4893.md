---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.51b460bb058f48935b59bf7ae02da3aa58624c449f1289fcd3fd1ce21a831c67
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorInteractionHost.TryResolveIdentity(Inno.Core.Identity.IdentityDomainID,System.Guid,Inno.Core.Identity.IdentityObject@)
title: IEditorInteractionHost.TryResolveIdentity
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: f4b7eb44aeff772ca534c4374370b7bc2686497ee6a6e655c85b6433356cff0c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `domainID`:** Identity domain that owns the object and any replacement generation.

**Parameter `persistentID`:** Stable object identity to resolve inside that domain.

**Parameter `target`:** Receives the current live object, or `null` when the domain or object is unavailable.

## Returns

`true` when the stable identity resolves in the requested domain.
