---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c18ac69787547547491625973d6757f254c86bcfb0b2b022001fec031ff85d29
symbol: engine:Inno.Rendering.Assets:M:Inno.Rendering.Assets.GeometryArtifact.Decode(System.ReadOnlySpan{System.Byte})
title: GeometryArtifact.Decode
kind: api
owners:
- Inno.Rendering.Assets
apiSurface: source-clr
sourceFingerprint: 34203f8b70185a33d909594e2e7cda0ce680092b3551e2d503ca2c89a67e67da
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `bytes`:** The complete artifact payload.

## Returns

The normalized geometry represented by the payload.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** Thrown when the artifact is empty, corrupt, truncated, or contains invalid ranges.
