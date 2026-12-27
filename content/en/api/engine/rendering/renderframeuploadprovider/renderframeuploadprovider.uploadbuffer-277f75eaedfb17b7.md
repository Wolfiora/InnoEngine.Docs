---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.277f75eaedfb17b75a84889102c93ce862637f08ef1f819711df3484f9ebe657
symbol: engine:Inno.Rendering:M:Inno.Rendering.RenderFrameUploadProvider.UploadBuffer(Inno.Rendering.RenderBufferUploadDescriptor,System.ReadOnlyMemory{System.Byte},System.String)
title: RenderFrameUploadProvider.UploadBuffer
kind: api
owners:
- Inno.Rendering
apiSurface: source-clr
sourceFingerprint: 006daf635b15a3242da10e65d0654636c0843acc57c2849ff3394e2300b4a78e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `descriptor`:** Element interpretation and permitted GPU uses.

**Parameter `data`:** Tightly packed complete element bytes.

**Parameter `name`:** Diagnostic name used when a backing page is allocated.

## Returns

A current-frame slice covering the uploaded elements.
