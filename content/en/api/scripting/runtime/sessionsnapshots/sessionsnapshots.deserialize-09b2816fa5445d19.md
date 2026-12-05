---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.09b2816fa5445d19e483bdf94cef23ac7c5972e4fc57803be3d2863f4a00287b
symbol: scripting:Inno.Runtime:M:InnoEngine.Core.SessionSnapshots.Deserialize``1(System.ReadOnlySpan{System.Byte},System.Threading.CancellationToken)
title: SessionSnapshots.Deserialize
kind: api
owners:
- Inno.Runtime
apiSurface: editor-script
sourceFingerprint: 2d70494e4965e96a4befe9e3882bf1e9d901f5253bf7dff73fb2085cb6da5112
apiScope: Runtime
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
