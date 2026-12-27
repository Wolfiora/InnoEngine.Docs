---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.41717e5f3d67367b4431890f9935df624130a16297d004dc866a25db6844425b
symbol: engine:Inno.UI:M:Inno.UI.UIRenderFrame.ApplyTo``2(System.Collections.Generic.IDictionary{Inno.UI.UIMeshHandle,``0},System.Collections.Generic.IDictionary{Inno.UI.UITextureHandle,``1},System.Func{Inno.UI.UIMeshUpdate,``0},System.Func{Inno.UI.UITextureUpdate,``1})
title: UIRenderFrame.ApplyTo
kind: api
owners:
- Inno.UI
apiSurface: source-clr
sourceFingerprint: 247cf941b6f8481067b65c7ba174fc17a00cca62f5ba6696402ef0b83a0dca78
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TMesh`:** Representation of a mesh in the consuming renderer.

**Type parameter `TImage`:** Representation of an image in the consuming renderer.

## Parameters

**Parameter `meshes`:** Retained mesh data for one surface.

**Parameter `textures`:** Retained image data for the same surface.

**Parameter `prepareMesh`:** Converts each changed mesh to its retained representation.

**Parameter `prepareImage`:** Converts each changed texture to its retained representation.
