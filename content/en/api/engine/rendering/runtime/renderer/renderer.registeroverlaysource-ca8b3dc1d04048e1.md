---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ca8b3dc1d04048e19cc1a6f366116b0e6198fc3c1c843d1d9b387593d0b54387
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.Renderer.RegisterOverlaySource(Inno.Rendering.Runtime.IRenderOverlaySource)
title: Renderer.RegisterOverlaySource
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: b156422ade6244df74fbc356caacc5be40dff74f392a7619d1f52cd89cc4dd43
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `source`:** The source owned by the registering module; the module must unregister it before retiring.

## Exceptions

**Exception `T:System.ArgumentException`:** The source is already registered.

**Exception `T:System.InvalidOperationException`:** The rendering owner is retiring.
