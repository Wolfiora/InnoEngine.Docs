---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.45bf47ecb82345492c9afd791cc066728339dbeb521e0a8356ad2c3d14853a6c
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSupervisor.#ctor(System.Guid,System.Func{System.Diagnostics.ProcessStartInfo},Inno.Scripting.Reload.ScriptWorkerBudget,System.Action{Inno.Scripting.Execution.ScriptExecutionIdentity,System.Diagnostics.Process,System.ReadOnlyMemory{System.Byte}},System.Action{Inno.Scripting.Execution.ScriptExecutionIdentity})
title: ScriptExecutionSupervisor.Constructor
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 6fd42c8ea92212f4090193ef61e8631f4e957d6eab2d7d5ccc3690b450990d08
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `productBuildID`:** The shipped Editor entry's build identity.

**Parameter `launch`:** Creates fresh launch options for the matching product entry.

**Parameter `workerBudget`:** The project-owned budget shared with the Authoring role.

**Parameter `receivePresentation`:** Optional platform consumer of opaque presentation metadata from the authenticated worker. The process is borrowed only during the callback.

**Parameter `retirePresentation`:** Drops pending presentation for a generation after its process has exited.
