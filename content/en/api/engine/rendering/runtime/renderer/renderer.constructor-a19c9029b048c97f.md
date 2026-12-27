---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a19c9029b048c97ff540aa37301562442aad929a2b1836e7c9ab531e38b08f9c
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.Renderer.#ctor(Inno.Extensibility.Types.TypeCatalog,Inno.Rendering.Runtime.RendererOptions,Inno.Rendering.Runtime.RenderOutput)
title: Renderer.Constructor
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: 08bada4e2917532d164a2f244fc687e463bd5b30fe604921d527bd255cc4a06e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `types`:** Extension types available to rendering.

**Parameter `options`:** Device and presentation inputs supplied by the application.

**Parameter `output`:** Optional session request destination that stays connected until this renderer retires.

## Exceptions

**Exception `T:System.ArgumentException`:** The contributor sequence contains a null entry or the same contributor more than once. No rendering generation is registered in this case.
