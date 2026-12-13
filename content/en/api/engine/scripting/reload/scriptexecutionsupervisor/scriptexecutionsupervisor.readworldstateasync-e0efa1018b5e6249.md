---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e0efa1018b5e6249e25e711232baffa5ce0ca50eadbe7c7551fc972fe19cd819
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSupervisor.ReadWorldStateAsync(Inno.Scripting.Execution.ScriptExecutionIdentity,System.Threading.CancellationToken)
title: ScriptExecutionSupervisor.ReadWorldStateAsync
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: a53ac3c27b1feb202f033dda9489b84f1509778911d03a6fd08694df56e2532d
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

The detached world state, or null when the generation or snapshot is unavailable.
