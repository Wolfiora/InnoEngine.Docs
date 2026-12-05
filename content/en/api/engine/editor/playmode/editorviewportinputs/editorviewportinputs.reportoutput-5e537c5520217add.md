---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5e537c5520217addaf4f644f2a64ed05f4369efe90fa283d601f78a6cbbd1957
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.EditorViewportInputs.ReportOutput(System.String,System.UInt64,System.Int32,System.Int32)
title: EditorViewportInputs.ReportOutput
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: 55bd05c6533a869bc4dc3b7aa5bcf9eb7b1441a96da2ed205c38e20f62a2c6e1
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

## Exceptions

**Exception `T:System.ArgumentOutOfRangeException`:** The target dimensions are negative or a resident output has no size.
