---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f62efc2e8d7783ce0ec0820cf5013e0bc57e1a42ac82f571562c3e928e29124a
symbol: scripting:Inno.Scene:M:InnoEngine.Scene.GameObject.GetComponent``1
title: GameObject.GetComponent
kind: api
owners:
- Inno.Scene
apiSurface: editor-script
sourceFingerprint: a0e82d1d20d90c6616d9653cbccd95cf98911f96c5ee9517c5d6e2e4d54641cd
apiScope: Runtime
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

A query for `T:InnoEngine.Scene.GameBehavior` includes the mandatory `T:InnoEngine.Scene.Transform`. Use a concrete type when looking for a specific script.
