---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.626c0c023afa60ed5985502110fb246865c467d779053a4e9694d0c84a045557
symbol: engine:Inno.Editor.Avalonia:M:Inno.Editor.Avalonia.AvaloniaPresentationProvider.#ctor(System.Func{Inno.Rendering.IRenderDevice,System.Func{Inno.Rendering.PersistentTextureHandle,Inno.Rendering.RenderTextureDescriptor}},System.Func{Inno.Rendering.IRenderDevice,System.Func{Inno.Rendering.RenderTextureDescriptor,Inno.Editor.Avalonia.AvaloniaSharedImage}},System.Action{Inno.Rendering.IRenderDevice},System.Boolean)
title: AvaloniaPresentationProvider.Constructor
kind: api
owners:
- Inno.Editor.Avalonia
apiSurface: source-clr
sourceFingerprint: 2d4b67e0972e2ddfa731b07e0e6b0f46200e0a8dc35d464f35ba03dffa83bdd8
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

**Parameter `raiseSettingsDuringAssetDrag`:** Whether native asset dragging needs temporary modeless Settings window elevation.
