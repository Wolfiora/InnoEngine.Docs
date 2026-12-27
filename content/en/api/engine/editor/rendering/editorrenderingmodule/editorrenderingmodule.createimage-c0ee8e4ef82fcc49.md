---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c0ee8e4ef82fcc49b9f4d286a60d8acfa11408946e7debd227769495c622b18f
symbol: engine:Inno.Editor.Rendering:M:Inno.Editor.Rendering.EditorRenderingModule.CreateImage(System.String,System.Int32,System.Int32,System.ReadOnlySpan{System.Byte})
title: EditorRenderingModule.CreateImage
kind: api
owners:
- Inno.Editor.Rendering
apiSurface: source-clr
sourceFingerprint: c4dc2d43d4031caf38b6b6e2da1426e9c44c9484df10df801466203f3d33d528
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `viewportID`:** The receiving viewport.

**Parameter `width`:** Pixel width.

**Parameter `height`:** Pixel height.

**Parameter `pixels`:** Top-down packed sRGB RGBA8 image.

## Returns

A composition owned by this viewport until its next rendered image.
