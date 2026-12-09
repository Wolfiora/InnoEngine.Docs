---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.507f219c13d44274655b00a96c103e0b6879372e70ec2973204258df99d3c860
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.IEditorModules.Get``1
title: IEditorModules.Get
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: dc6629d56f276b937b54c0ba63e77775d99b09610b0bc655e19a4426c140aec4
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TModule`:** The requested module type or capability interface.

## Returns

The live module. Use it within the current callback.

## Exceptions

**Exception `T:System.InvalidOperationException`:** No available module implements the requested type.
