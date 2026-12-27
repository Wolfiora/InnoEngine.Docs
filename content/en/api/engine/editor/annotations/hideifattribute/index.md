---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.editor.annotations.0043bd3df1594a32
symbol: engine:Inno.Editor.Annotations:T:Inno.Editor.Annotations.HideIfAttribute
title: HideIfAttribute
kind: api
owners:
- Inno.Editor.Annotations
apiSurface: source-clr
sourceFingerprint: 8f80616f4f5a7c1f04241c791da3d220c0154dd5ac60356f6c71179970d02add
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
[HideIf(nameof(count), expectedValue: 0)]

```
