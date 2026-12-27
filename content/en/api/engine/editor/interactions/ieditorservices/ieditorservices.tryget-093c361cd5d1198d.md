---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.093c361cd5d1198d3f3ac8e2d8de39308487501aeba342f7d1bd0088328d0f56
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorServices.TryGet``1(``0@)
title: IEditorServices.TryGet
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 2f2bc03282ef7140d717863412177f3c82decdb993c61e161906721fcfe2bfb3
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TService`:** The requested service type or contract interface.

## Parameters

**Parameter `service`:** Receives the host-owned service when exactly one implements the contract; otherwise `null`.

## Returns

`true` when one host service implements the contract; otherwise `false`.

## Exceptions

**Exception `T:System.InvalidOperationException`:** More than one host service implements the requested contract.
