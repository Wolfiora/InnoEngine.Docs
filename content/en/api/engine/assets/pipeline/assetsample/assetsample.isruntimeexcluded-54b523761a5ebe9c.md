---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.54b523761a5ebe9cda0f50704672665623b1f2bff21b89ce2f9269e2c36fa584
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.AssetSample.IsRuntimeExcluded(Inno.Assets.AssetPath,System.Boolean)
title: AssetSample.IsRuntimeExcluded
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: 2598a937e330f30dd7af395d5620623c6daab6833b126b62ee7ac2949b094b67
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `path`:** The isolated source path to inspect.

**Parameter `isDirectory`:** Whether the path itself represents a directory.

## Returns

`true` when any directory segment starts with `~`, including in the writable Project source.
