---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d0a7f83e0cacad5b48959b8a909f0f817ceb6e48d5e54553c520e02447deb266
symbol: engine:Inno.Adapter.Presentation:M:Inno.Adapter.Presentation.ExecutionPresentationOutput.#ctor(System.Action{System.Int32,System.Int32},System.Func{System.ValueTuple{System.Boolean,System.UInt64,System.UInt64}},System.Func{Inno.Rendering.PersistentTextureHandle},System.Action)
title: ExecutionPresentationOutput.Constructor
kind: api
owners:
- Inno.Adapter.Presentation
apiSurface: source-clr
sourceFingerprint: 09a49c2afcae934f839df8827f7fd5b9b705c7e7c71682b039ea35fcaa05e521
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `prepare`:** Prepares the output for the requested pixel extent before submitting a frame.

**Parameter `complete`:** Returns publication status and the exact stamp sent with a composed image. Native windows return zero for both stamp fields.

**Parameter `acquire`:** Acquires a writable destination for this frame, or an invalid handle when capacity is exhausted. Null selects the device's primary surface.

**Parameter `retire`:** Releases the output before device disposal.
