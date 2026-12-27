---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.98cc2372e85973387f5850042f0fc7e360089b083551a959562bf762912c8c01
symbol: engine:Inno.Editor.Avalonia:M:Inno.Editor.Avalonia.AvaloniaPresentationProvider.#ctor(System.Func{Inno.Rendering.IRenderDevice,System.Func{Inno.Rendering.PersistentTextureHandle,Inno.Rendering.RenderTextureDescriptor}},System.Func{Inno.Rendering.IRenderDevice,System.Func{Inno.Rendering.RenderTextureDescriptor,Inno.Editor.Avalonia.AvaloniaSharedImage}},System.Action{Inno.Rendering.IRenderDevice},System.Func{System.String,Inno.Editor.Avalonia.AvaloniaWorkerOutput},System.Boolean)
title: AvaloniaPresentationProvider.Constructor
kind: api
owners:
- Inno.Editor.Avalonia
apiSurface: source-clr
sourceFingerprint: b7eff97ab269e8266b4b8cb16de9a82510a026f68e4ccb7df99a6a2e035ed13a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `describe`:** Binds the renderer's texture descriptor lookup.

**Parameter `allocate`:** Binds the renderer's shareable image allocator.

**Parameter `flushRetirements`:** Completes pending destruction of shareable textures between frames.

**Parameter `createWorkerOutput`:** Creates an adapter for the requested worker viewport on the presentation thread.

**Parameter `raiseSettingsDuringAssetDrag`:** Whether native asset dragging needs temporary modeless Settings window elevation.
