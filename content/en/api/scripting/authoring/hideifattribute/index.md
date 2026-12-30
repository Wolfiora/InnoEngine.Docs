---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.editor.annotations.runtime-script.36f1baa96c8dd772
symbol: scripting:Inno.Editor.Annotations:T:InnoEditor.Annotations.HideIfAttribute
title: HideIfAttribute
kind: api
owners:
- Inno.Editor.Annotations
apiSurface: editor-script
sourceFingerprint: 54e6de11e1f18c9650755ad2dc02bb8617f2963242cc1a1ff190b5e1951a8eef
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

This affects the default Inspector only. It does not grant or deny writes. Name the argument when comparing against zero to select the equality overload: `[HideIf(nameof(count), expectedValue: 0)]` hides the property while `count` equals zero.
