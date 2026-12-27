---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.507f219c13d44274655b00a96c103e0b6879372e70ec2973204258df99d3c860
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.IEditorModules.Get``1
title: IEditorModules.Get
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 4bfe77ba52ec5ae7e8e4b469689239f24ea4d399147bbb045ebb5165ae35048d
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

The live module. Values retrieved during start may be cached until stop.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The match is missing or ambiguous, or starting it would create a dependency cycle.
