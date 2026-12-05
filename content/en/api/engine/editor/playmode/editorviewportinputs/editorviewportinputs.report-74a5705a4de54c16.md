---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.74a5705a4de54c16f1fc19d019e7a9f64e9702278206bc19fac794359149a6de
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.EditorViewportInputs.Report(System.String,System.UInt32,System.Numerics.Vector2,System.Numerics.Vector2,System.Boolean,System.Boolean)
title: EditorViewportInputs.Report
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: daa95cd24445738074027e35c8b448e38292101021ffd547ca9f867fd6d42b46
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `viewportID`:** Registered rendering identity; unregistered images are ignored.

**Parameter `presentationViewportID`:** The presentation viewport containing the image.

**Parameter `origin`:** Window-local image origin in logical pixels.

**Parameter `size`:** Image size in logical pixels.

**Parameter `focused`:** Whether this specific image control owns keyboard focus.

**Parameter `hovered`:** Whether this image admits pointer interaction.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The image is reported twice or the calling thread is wrong.
