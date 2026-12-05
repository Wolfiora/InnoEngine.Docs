---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.badf57fe55c0bcbbf0a6af8e1fc9dc346efc40c80e1f7a8e5e307b7a3ad7d106
symbol: engine:Inno.Runtime:M:Inno.Runtime.Random.Range(System.Single,System.Single)
title: Random.Range
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: 9a3f3ad8201934d6187de8d29dee4e90d1eaecf8d4df5791feeedf76aa809b9d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `min`:** The inclusive lower bound.

**Parameter `max`:** The exclusive upper bound; equal bounds return `min`.

## Returns

A value in \[`min`, `max`).

## Exceptions

**Exception `T:System.ArgumentOutOfRangeException`:** Thrown when a bound is not finite or `max` is less than `min`.

**Exception `T:System.InvalidOperationException`:** Thrown when no runtime session is bound to the current thread.
