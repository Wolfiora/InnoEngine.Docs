---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.34cdeb94d3f7be3c2a1f389919a444687dc2f40b5e848c560d9d46c60ae709db
symbol: scripting:Inno.Input:M:InnoEngine.Input.Gamepad.GetValue(InnoEngine.Input.InputDeviceState,InnoEngine.Input.GamepadControl,System.Double)
title: Gamepad.GetValue
kind: api
owners:
- Inno.Input
apiSurface: editor-script
sourceFingerprint: e2a145b2ebd2669a72c5088c55a92c423af4c1698850f8db1229b0c30f5a95d0
apiScope: Runtime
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
