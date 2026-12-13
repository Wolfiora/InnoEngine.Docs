---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.191a6c89916bb88ce3b68c39f5033b0e7b09c3ab5e7b7adae1e5dc4849643090
symbol: engine:Inno.Build:M:Inno.Build.ContentPackWriter.WriteAsync(System.String,System.String,Inno.Core.Serialization.SerializationGeneration,System.Threading.CancellationToken)
title: ContentPackWriter.WriteAsync
kind: api
owners:
- Inno.Build
apiSurface: source-clr
sourceFingerprint: 2ab375bf08d9407fbf2267cc2662886ae605ea8153f6fba0d0df0f34bb31ec41
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `sourceRoot`:** The input tree containing the files to package.

**Parameter `contentRoot`:** The separate directory for the staged and published pack.

**Parameter `serialization`:** The borrowed converter generation used to encode the content index.

**Parameter `cancellationToken`:** Cancels packing before the pack is published.

## Returns

The published path and the SHA-256 identity of the complete pack.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** A payload or the complete pack exceeds the default runtime reading limits.
