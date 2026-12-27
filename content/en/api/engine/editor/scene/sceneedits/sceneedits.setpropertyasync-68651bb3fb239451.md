---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.68651bb3fb239451a0f58afba6e71837542e4a3447271b17b9ed3219b890f659
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.SetPropertyAsync``1(Inno.Editor.Scene.ScenePropertySnapshot,``0,System.Threading.CancellationToken)
title: SceneEdits.SetPropertyAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 2669901daedc87abc3223b9eb0000e326b5e9d4ddebc589c79568dd3ea29ac15
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `T`:** The property's exact declared value type.

## Parameters

**Parameter `property`:** A current snapshot returned by SceneQueries.

**Parameter `value`:** The proposed value, without borrowed engine object references.

**Parameter `cancellationToken`:** Cancels before the owner admits the request.

## Returns

The owning world's authoritative result.
