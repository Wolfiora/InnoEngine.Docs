---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.92035ad27776757b641c4a270c0d2580986865ecbae3b401b057ba5cf457d522
symbol: engine:Inno.Editor.PlayMode:T:Inno.Editor.PlayMode.EditorPreviewCapture
title: EditorPreviewCapture
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: e93dd69c76a04ffd6e817e960eeb409cb4b2c46cd6cd69c590bae6d131667ac5
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The capture finishes on a later Editor frame: it renders an unrendered preview at the project's Game presentation size, waits until no shader or texture the output depends on is still compiling, and completes with the written file's `path`, `mimeType`, `width` and `height`. It fails with the awaited step after sixty seconds and is canceled when the preview retires.
