---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.editor.annotations.09f10095a7f506b3
symbol: engine:Inno.Editor.Annotations:T:Inno.Editor.Annotations.ShowIfAttribute
title: ShowIfAttribute
kind: api
owners:
- Inno.Editor.Annotations
apiSurface: source-clr
sourceFingerprint: 85befb205dae7e9d656f66b7587c005ddff086c6d3ffe179beb29e4e2c29c8b2
contracts:
- api.projects.inno-editor-annotations#loading-and-script-availability

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
aliases: []
---

## Remarks

This affects the default Inspector only. It does not grant or deny writes. Name the argument when comparing against zero to select the equality overload.

## Example

```csharp
[ShowIf(nameof(count), expectedValue: 0)]

```
