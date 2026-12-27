---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.03fb5320da0702cd8d7eb312f36ff40f5fcefbafc6386a0cb2e0ee17eb575fd8
symbol: engine:Inno.Runtime:M:Inno.Runtime.RuntimeModulePipeline.Get``1
title: RuntimeModulePipeline.Get
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: 69b0fd4d0b1a6da236a1a4761b18386feda2650289a2defdbd09be6dd63ff00d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TFeature`:** The module contract or concrete module type required by the composition root.

## Returns

The unique compatible module owned by this pipeline.

## Exceptions

**Exception `T:System.InvalidOperationException`:** Thrown when no compatible module exists or more than one compatible module is active.

**Exception `T:System.ObjectDisposedException`:** Thrown after this pipeline has been disposed.
