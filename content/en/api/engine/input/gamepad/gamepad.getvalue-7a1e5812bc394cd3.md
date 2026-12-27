---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7a1e5812bc394cd30cde0d6015d6e80a683e3785d05ad1d043823b10eee49efa
symbol: engine:Inno.Input:M:Inno.Input.Gamepad.GetValue(Inno.Input.InputDeviceState,Inno.Core.Input.GamepadControl,System.Double)
title: Gamepad.GetValue
kind: api
owners:
- Inno.Input
apiSurface: source-clr
sourceFingerprint: a72d31d3ca8d245104572a0d55211b40ee1038f39b1035537334ce3a5fd16ce7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `device`:** A connected standard gamepad snapshot.

**Parameter `control`:** The control to read.

**Parameter `deadZone`:** Axis magnitude below which the result is zero; from zero inclusive to one exclusive.

## Returns

The normalized value after dead-zone rescaling, or zero for an unreported control.
