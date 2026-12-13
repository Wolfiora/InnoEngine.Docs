---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2c5aec87e74b450cd43fc85a9b4527041ec8fe626d575df48a58277ceffe1b70
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSupervisor.TryPublish(Inno.Scripting.Execution.ScriptExecutionIdentity,System.Nullable{Inno.Scripting.Execution.ScriptExecutionIdentity})
title: ScriptExecutionSupervisor.TryPublish
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 104f754a535dcae124b58967de61ab0385601837cf57462745a5d1a1fc16135d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `candidate`:** The exact candidate accepted by the owner for publication.

**Parameter `expectedActive`:** The active generation that the owner prepared to replace, or null for initial publication.

## Returns

True if authority transferred, or false when publication is currently unavailable.

## Remarks

Replacing a live generation of the same session after an admitted frame requires its current checkpoint.
