---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.05a3904e479bf531bedcdd4f3a9d3c7630c2687980b65e5cff31c03dc9c9e6fc
symbol: engine:Inno.Runtime:M:Inno.Runtime.RuntimeSession.CaptureSceneSnapshot(System.Int32,System.Boolean,System.Threading.CancellationToken)
title: RuntimeSession.CaptureSceneSnapshot
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: c603ebecd36162c263e2226a6c6b5c78f4cc1c783661a279316f1e379d637766
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `maximumScenes`:** Maximum number of scenes to capture.

**Parameter `sameDeployment`:** Preserve live prefab instance state for recovery with identical artifacts.

**Parameter `cancellationToken`:** Cancels between scenes.

## Returns

Immutable scene values independent of the session and its script generation.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** The scene count exceeds the supplied limit.
