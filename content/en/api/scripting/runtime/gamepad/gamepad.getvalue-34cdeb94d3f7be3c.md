---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.34cdeb94d3f7be3c2a1f389919a444687dc2f40b5e848c560d9d46c60ae709db
symbol: scripting:Inno.Input:M:InnoEngine.Input.Gamepad.GetValue(InnoEngine.Input.InputDeviceState,InnoEngine.Input.GamepadControl,System.Double)
title: Gamepad.GetValue
kind: api
owners:
- Inno.Input
apiSurface: editor-script
sourceFingerprint: 4d27d15bdb8194822257d280287e37ab02668a16ab39c9dc68ff2e0729036376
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
