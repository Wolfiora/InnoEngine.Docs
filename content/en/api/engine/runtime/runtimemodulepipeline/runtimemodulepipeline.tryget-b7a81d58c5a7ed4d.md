---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b7a81d58c5a7ed4d842b9f7ae5fff4db5760600cf3bff6067c5bd62b31cb2667
symbol: engine:Inno.Runtime:M:Inno.Runtime.RuntimeModulePipeline.TryGet``1(``0@)
title: RuntimeModulePipeline.TryGet
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: 17ebc1e71d6f3c8b3eddeab56b87b9da96980d7e09c94d76083d76ea4e06db5d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TFeature`:** The module contract or concrete module type that this composition may omit.

## Parameters

**Parameter `module`:** The unique compatible module, or `null` when none is active.

## Returns

`true` when exactly one compatible module is active.

## Exceptions

**Exception `T:System.InvalidOperationException`:** Thrown when more than one compatible module is active.

**Exception `T:System.ObjectDisposedException`:** Thrown after this pipeline has been disposed.
