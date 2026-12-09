---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3964297c8462c6f4996c3472b24fcd7e1d15063bdffae8f2fe659da0b6ca9108
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorModalExtension.TryPresent``1(System.Action{``0})
title: EditorModalExtension.TryPresent
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 434ea1432e10352360fc62a84cb10d60ff258f18aab93c8bdcffa331708ac5f2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TModal`:** The supported presentation contract.

## Parameters

**Parameter `present`:** The callback receiving the borrowed modal.

## Returns

True when this extension implements the contract and the callback succeeds.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The callback is null.
