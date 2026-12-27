---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2e685887a81d0c157c038fe0355e4194c0f729460051c8376b3988f8ee11918f
symbol: engine:Inno.Editor.Rendering:M:Inno.Editor.Rendering.EditorExecutionViewport.TrySubmit(Inno.Rendering.Runtime.Renderer,System.String,Inno.References.ContentReadScope,Inno.Rendering.Runtime.RenderOutputInput,Inno.Rendering.RenderTarget,System.ValueTuple{System.Int32,System.Int32},System.Boolean,System.ValueTuple{System.Numerics.Vector2,System.Single,System.Numerics.Vector2,Inno.Core.Identity.IdentityObject},Inno.Editor.Rendering.EditorDocumentView)
title: EditorExecutionViewport.TrySubmit
kind: api
owners:
- Inno.Editor.Rendering
apiSurface: source-clr
sourceFingerprint: 65bc9ce917dbc6a5dcf01cf9c6f91ddd79f9b7ce8267b7586cbf301f1069c202
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `renderer`:** The execution device's renderer.

**Parameter `viewportID`:** Stable identity of this world output.

**Parameter `content`:** Content visible to this frame.

**Parameter `input`:** Input snapshot from the same world.

**Parameter `target`:** Color target or backbuffer for this frame.

**Parameter `size`:** Physical extent in pixels.

**Parameter `scene`:** Whether to build the independent Scene view rather than Game.

**Parameter `gesture`:** Scene drag relative to image height, wheel steps, normalized zoom anchor and the live target to frame. Only the current Scene submission may consume this request.

**Parameter `document`:** Optional isolated Edit snapshot. Its camera and hit data stay separate from Play.

## Returns

Whether a contributor submitted a frame.
