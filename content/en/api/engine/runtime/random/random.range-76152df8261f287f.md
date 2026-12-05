---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.76152df8261f287ffe5d93e5f03bbe0bf0e5911be0adba8e4d9a0d07566131a2
symbol: engine:Inno.Runtime:M:Inno.Runtime.Random.Range(System.Int32,System.Int32)
title: Random.Range
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: 7d4c71a0f5c75d13db68edfb3da1520ee69e57d1615fe55bbdd878f4d479a6f2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `minInclusive`:** The inclusive lower bound.

**Parameter `maxExclusive`:** The exclusive upper bound; equal bounds return `minInclusive`.

## Returns

A value in \[`minInclusive`, `maxExclusive`).

## Exceptions

**Exception `T:System.ArgumentOutOfRangeException`:** Thrown when `maxExclusive` is less than `minInclusive`.

**Exception `T:System.InvalidOperationException`:** Thrown when no runtime session is bound to the current thread.
