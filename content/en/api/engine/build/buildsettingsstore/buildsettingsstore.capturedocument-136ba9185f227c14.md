---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.136ba9185f227c1490a9ef875169aa7f2ad7ffae150fbb2c4ea13fba5dff6fc2
symbol: engine:Inno.Build:M:Inno.Build.BuildSettingsStore.CaptureDocument(Inno.Build.BuildSettings)
title: BuildSettingsStore.CaptureDocument
kind: api
owners:
- Inno.Build
apiSurface: source-clr
sourceFingerprint: 44782745a7daac64a667cee45ad9ca0dd7fb76459d2c86eb1c2686a8d059a78a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `settings`:** Caller-owned candidate copied during this synchronous call.

## Returns

Independently owned current-format bytes suitable for history or later restoration.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** The candidate violates the build-default contract; the stored document remains unchanged.
