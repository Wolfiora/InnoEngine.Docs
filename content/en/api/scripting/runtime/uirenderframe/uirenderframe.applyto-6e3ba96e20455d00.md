---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6e3ba96e20455d005bf4f9bd7c41942f825c523b0be652b0cdb75d84ad6a6dda
symbol: scripting:Inno.UI:M:InnoEngine.UI.UIRenderFrame.ApplyTo``2(System.Collections.Generic.IDictionary{InnoEngine.UI.UIMeshHandle,``0},System.Collections.Generic.IDictionary{InnoEngine.UI.UITextureHandle,``1},System.Func{InnoEngine.UI.UIMeshUpdate,``0},System.Func{InnoEngine.UI.UITextureUpdate,``1})
title: UIRenderFrame.ApplyTo
kind: api
owners:
- Inno.UI
apiSurface: editor-script
sourceFingerprint: 0ff19a76722e0d8d83d097711ce48a4169e87a65705aca4c36ca007a27d635d2
apiScope: Runtime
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
