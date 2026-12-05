---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a860409a657eaf1efbd10e6e0c9856fae7619c7f5533352a3a6759575a18a16e
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.EditorViewportInputCapture.Report(System.UInt32,System.Numerics.Vector2,System.Numerics.Vector2,System.Boolean,System.Boolean)
title: EditorViewportInputCapture.Report
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: ed0aa0b56a6031f503106fe674fc390c13b4ebddb7e9787bdcf9e576c0f9c212
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `viewportID`:** The presentation viewport containing the game or preview output.

**Parameter `origin`:** The image's upper-left corner relative to that window.

**Parameter `size`:** The visible image size in logical pixels.

**Parameter `focused`:** Whether the viewport is selected and its platform window has focus.

**Parameter `hovered`:** Whether the image is inside the frontmost interactive presentation surface.

## Returns

`true` when the viewport and its platform window both own focus.
