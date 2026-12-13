---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.afb81ab62bfc683d91545979093e465c3342a671cdb8a807051f89c826409ed4
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSupervisor.CaptureCheckpointAsync(Inno.Scripting.Execution.ScriptExecutionIdentity,System.Threading.CancellationToken)
title: ScriptExecutionSupervisor.CaptureCheckpointAsync
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 1172e9555d4ab73a36900e9d6880516923054ca9722924f38a741ba7ebc6b18b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `identity`:** The exact published generation expected by the caller.

**Parameter `cancellationToken`:** Cancels the exchange. A failed exchange revokes authority and begins retirement.

## Returns

A point-in-time checkpoint, or null if admission or capture was declined.
