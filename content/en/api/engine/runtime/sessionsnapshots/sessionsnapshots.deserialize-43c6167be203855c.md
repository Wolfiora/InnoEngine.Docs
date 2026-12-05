---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.43c6167be203855c454ca6d3013fb87dc2c22341cf617cdfc1e2a6de6e469612
symbol: engine:Inno.Runtime:M:Inno.Runtime.SessionSnapshots.Deserialize``1(System.ReadOnlySpan{System.Byte},System.Threading.CancellationToken)
title: SessionSnapshots.Deserialize
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: 83f30fb10c44d0138c23bfb126d6955956adc1ff5fd5c5ebc0d347499f9e3ca7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `T`:** The exact concrete serializable model declaration expected in the current converter generation.

## Parameters

**Parameter `bytes`:** Borrowed complete engine-format data; the method does not retain the supplied memory.

**Parameter `cancellationToken`:** Checked before admission and after conversion. Cancellation discards the candidate instead of applying it.

## Returns

A new candidate whose asset references resolve to canonical objects borrowed from this session's asset owner.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** The input is corrupt or an asset reference is missing, incompatible or resolved to the wrong identity.

**Exception `T:System.InvalidOperationException`:** No live owner-thread scope exists, the declaration contains live engine objects, or conversion fails.

**Exception `T:System.NotSupportedException`:** The custom session did not compose asset reference resolution.

**Exception `T:System.OperationCanceledException`:** Cancellation was observed before returning the candidate.
