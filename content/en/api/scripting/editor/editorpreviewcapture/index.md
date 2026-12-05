---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2ffdeb844f507e2be918088f1ff45c9262a044395d23afa6bb9a3c5fb6ce74b7
symbol: scripting:Inno.Editor.PlayMode:T:InnoEditor.PlayMode.EditorPreviewCapture
title: EditorPreviewCapture
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: editor-script
sourceFingerprint: ff1123e621e5751374ad0134ced095503f18036cd77c8ebfb4b0071a5c128330
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The capture finishes on a later Editor frame: it renders an unrendered preview at the project's Game presentation size, waits until no shader or texture the output depends on is still compiling, and completes with the written file's `path`, `mimeType`, `width` and `height`. It fails with the awaited step after sixty seconds and is canceled when the preview retires.
