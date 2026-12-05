---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.38fb851b5d68607448bfd4789536cc66a16b6d3749f8cfecd3a96d3ec4565d5f
symbol: scripting:Inno.Runtime:M:InnoEngine.Core.Random.Range(System.Int32,System.Int32)
title: Random.Range
kind: api
owners:
- Inno.Runtime
apiSurface: editor-script
sourceFingerprint: d141a5ef420ccf8d41f9860447f82333fdf063301d4e838b470f008d7fcaa567
apiScope: Runtime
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
