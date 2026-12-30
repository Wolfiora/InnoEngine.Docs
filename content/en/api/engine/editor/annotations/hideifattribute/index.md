---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.editor.annotations.0043bd3df1594a32
symbol: engine:Inno.Editor.Annotations:T:Inno.Editor.Annotations.HideIfAttribute
title: HideIfAttribute
kind: api
owners:
- Inno.Editor.Annotations
apiSurface: source-clr
sourceFingerprint: 381dad78baef2b749f480b56f292cc40f2060dcd8e4b1404b71628ed308ecf69
contracts:
- api.projects.inno-editor-annotations#loading-and-script-availability

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
aliases: []
---

## Remarks

This affects the default Inspector only. It does not grant or deny writes. Name the argument when comparing against zero to select the equality overload: `[HideIf(nameof(count), expectedValue: 0)]` hides the property while `count` equals zero.
