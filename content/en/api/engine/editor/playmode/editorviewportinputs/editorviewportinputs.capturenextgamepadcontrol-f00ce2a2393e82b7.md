---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f00ce2a2393e82b77c2bfdaf524374229db3a408dfb9a61389dc04e6d908a81c
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.EditorViewportInputs.CaptureNextGamepadControl(System.Action{Inno.Core.Input.GamepadControl})
title: EditorViewportInputs.CaptureNextGamepadControl
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: 0a005c763b18e5ee5081daeda6d1c6eface095071211f5da6d4090f5f4d35bba
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `assign`:** Receives the control once, on the owner thread, before delivery to a game view.

## Returns

A lease to cancel the capture when the binding view loses focus or closes.

## Exceptions

**Exception `T:System.InvalidOperationException`:** A view is already listening, or the calling thread is wrong.
