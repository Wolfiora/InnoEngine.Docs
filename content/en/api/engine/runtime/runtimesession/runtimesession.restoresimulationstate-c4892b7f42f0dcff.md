---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c4892b7f42f0dcff5046af90330a8c2447169ade7ca89f3f73a09cb0e95f8727
symbol: engine:Inno.Runtime:M:Inno.Runtime.RuntimeSession.RestoreSimulationState(System.ReadOnlySpan{System.Byte})
title: RuntimeSession.RestoreSimulationState
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: dc3fbb097fdaeac10f7c384892591a53ead1247155812524ffe8047184a0244c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `state`:** The fixed-size image from `M:Inno.Runtime.RuntimeSession.CaptureSimulationState`.

## Exceptions

**Exception `T:System.InvalidOperationException`:** This session has already advanced a local frame.

**Exception `T:System.IO.InvalidDataException`:** The supplied image has an invalid size or state.
