---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.editor.annotations.09f10095a7f506b3
symbol: engine:Inno.Editor.Annotations:T:Inno.Editor.Annotations.ShowIfAttribute
title: ShowIfAttribute
kind: api
owners:
- Inno.Editor.Annotations
apiSurface: source-clr
sourceFingerprint: f6bd3d2bd0fcb2ae47178a526ffb597e78c093193beffc75ee7253737818d839
contracts:
- api.projects.inno-editor-annotations#loading-and-script-availability

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
aliases: []
---

## Remarks

This affects the default Inspector only. It does not grant or deny writes. Name the argument when comparing against zero to select the equality overload: `[ShowIf(nameof(count), expectedValue: 0)]` shows the property while `count` equals zero.
