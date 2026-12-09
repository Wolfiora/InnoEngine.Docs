---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.43f37cf53fcf6d96fa6b943aa4ca1e05db0209498f1aa7b2646ec87aa2140dc7
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorPanelExtension.TryPresent``1(System.Action{``0})
title: EditorPanelExtension.TryPresent
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: ad4e9d33bc7f2d6e186b9b1103266093a04fff4031b395bc0d13a71945fb0841
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TPanel`:** The presentation contract.

## Parameters

**Parameter `present`:** The callback that borrows the active panel.

## Returns

Whether a compatible panel completed the callback.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The callback is null.
