---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.431928f0d9854f11dcf106cfdce8597f0d7c366a1d843ef4aee3698a450a8722
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.IAuthoringModuleRuntime.Update(System.Single,System.Single,System.Boolean,System.Byte[])
title: IAuthoringModuleRuntime.Update
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 1e7a6dd18f3b2079393dd93f35c39dbb1a9755fa8be3aa3c6fc2d9c478e00b6d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `deltaTime`:** Elapsed editor time in seconds.

**Parameter `totalTime`:** The editor clock in seconds.

**Parameter `isFocused`:** Whether an editor viewport has focus.

**Parameter `reply`:** Result of the previous interaction, or null while the editor is still processing it.

## Returns

The next module interaction or an empty payload when idle.
