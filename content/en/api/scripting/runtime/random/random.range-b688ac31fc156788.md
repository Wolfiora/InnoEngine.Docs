---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b688ac31fc1567881a787179569da167e7457478465097a8ce04ccdccf4fc939
symbol: scripting:Inno.Runtime:M:InnoEngine.Core.Random.Range(System.Single,System.Single)
title: Random.Range
kind: api
owners:
- Inno.Runtime
apiSurface: editor-script
sourceFingerprint: 50a5589dddb14ddbc6b761288742e0db543f9c6fdb538e716b75725c6cfbf5d1
apiScope: Runtime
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
