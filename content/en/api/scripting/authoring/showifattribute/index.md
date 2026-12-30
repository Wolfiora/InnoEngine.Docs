---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.editor.annotations.runtime-script.0a66fdc5c8fd5f7d
symbol: scripting:Inno.Editor.Annotations:T:InnoEditor.Annotations.ShowIfAttribute
title: ShowIfAttribute
kind: api
owners:
- Inno.Editor.Annotations
apiSurface: editor-script
sourceFingerprint: 3da7ec99e825837252ff1e42da9d4a5493c9aed5d188279724679120efdc0092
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

This affects the default Inspector only. It does not grant or deny writes. Name the argument when comparing against zero to select the equality overload: `[ShowIf(nameof(count), expectedValue: 0)]` shows the property while `count` equals zero.
