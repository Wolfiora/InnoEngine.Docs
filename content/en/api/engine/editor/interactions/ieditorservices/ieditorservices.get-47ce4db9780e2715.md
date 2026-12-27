---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.47ce4db9780e271521af63be4fee3f1a3bf286ddc19bd0664b72df3a6881563f
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorServices.Get``1
title: IEditorServices.Get
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: ed9ab9ab82a6c6c363f2f2a382bab2854fe603f79b36c495a80dbc22a445cfbe
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TService`:** The requested service type or contract interface.

## Returns

The host-owned service. It outlives every module generation.

## Exceptions

**Exception `T:System.InvalidOperationException`:** No host service implements the requested contract, or more than one does.
