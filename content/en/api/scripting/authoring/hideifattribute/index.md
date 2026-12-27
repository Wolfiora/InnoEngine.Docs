---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.editor.annotations.runtime-script.36f1baa96c8dd772
symbol: scripting:Inno.Editor.Annotations:T:InnoEditor.Annotations.HideIfAttribute
title: HideIfAttribute
kind: api
owners:
- Inno.Editor.Annotations
apiSurface: editor-script
sourceFingerprint: d332445d5f7d85ba5c664a880b0a1ac8178488fff68070e4f405a7b02184b6ed
apiScope: Authoring
contracts:
- api.projects.inno-editor-annotations#loading-and-script-availability
- manual.scripting.use-script-api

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
