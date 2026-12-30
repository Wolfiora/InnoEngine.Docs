---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3c197c377a788fbe9f844fd125ece2aebda3b8587d874ea6374b8a5abcfd3283
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.EditorViewportInputs.ReportOutput(System.String,System.UInt64,System.Int32,System.Int32,System.String)
title: EditorViewportInputs.ReportOutput
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: cf1293953c8d3e3df18ada0bda516d91c24e11d2499122f997447ee33846103f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `viewportID`:** The rendering identity owned by the endpoint.

**Parameter `generation`:** The resident output generation, or zero while unavailable.

**Parameter `pixelWidth`:** The current target width, or zero when unavailable.

**Parameter `pixelHeight`:** The current target height, or zero when unavailable.

**Parameter `unavailableReason`:** Why the presentation owner cannot produce an output, or `null` while one is resident or pending.

## Exceptions

**Exception `T:System.ArgumentException`:** A resident output also states a reason for being unavailable.

**Exception `T:System.ArgumentOutOfRangeException`:** The target dimensions are negative or a resident output has no size.
