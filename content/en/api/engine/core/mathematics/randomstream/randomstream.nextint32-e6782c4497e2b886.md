---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e6782c4497e2b886ec06fca4be8f740331d848c157d308624bce872746e852de
symbol: engine:Inno.Core.Mathematics:M:Inno.Core.Mathematics.RandomStream.NextInt32(System.Int32,System.Int32)
title: RandomStream.NextInt32
kind: api
owners:
- Inno.Core.Mathematics
apiSurface: source-clr
sourceFingerprint: 9c31d0e5f30b057b54c9d64418da01ca6f850321d415d27791478067b719c102
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `minInclusive`:** The inclusive lower bound.

**Parameter `maxExclusive`:** The exclusive upper bound, or the lower bound for an empty interval.

## Returns

The sample, or the common bound without advancing the stream if both bounds are equal.

## Exceptions

**Exception `T:System.ArgumentOutOfRangeException`:** The upper bound is below the lower bound.
