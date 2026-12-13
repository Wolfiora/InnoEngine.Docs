---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6fadeaa36eee397d3edc63132dbf58e9fa20d3cb94d6123bfbd2cf64112c2349
symbol: engine:Inno.Runtime:M:Inno.Runtime.RuntimeSession.CaptureSceneSet(System.Int32,System.Int32,System.Threading.CancellationToken)
title: RuntimeSession.CaptureSceneSet
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: 715f8fbc9323e912689ecb73ea6991bea9bdf9eb5a65b6873ca177fb5c5bf016
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `maximumScenes`:** Maximum number of scenes in the capture.

**Parameter `maximumBytes`:** Maximum combined encoded size of the captured scenes.

**Parameter `cancellationToken`:** Cancels between scene captures.

## Returns

Detached scene payloads in load order and the persistent active scene identity.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** The scene set exceeds the capture budget.
