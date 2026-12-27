---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.40a37f1d92a0a3d648af208a2f02aa086c2246999d4effed18ce5c359114aab5
symbol: engine:Inno.Scene:M:Inno.Scene.GameObject.GetComponent``1
title: GameObject.GetComponent
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 932cd291f9b0ed981f30f9be14cc2ed2f16501be8eebe789e52cca3facdef151
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TComponent`:** Requested component type.

## Returns

The first matching component.

## Exceptions

**Exception `T:System.InvalidOperationException`:** Thrown when no matching component exists.

## Remarks

A query for `T:Inno.Scene.GameBehavior` includes the mandatory `T:Inno.Scene.Components.Transform`. Use a concrete type when looking for a specific script.
