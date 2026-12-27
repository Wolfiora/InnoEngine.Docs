---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.51a88d6389a9110820a76a6df593aee77cc24431383035b6b672886c76e84abf
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSupervisor.ExchangeAuditionAsync(Inno.Scripting.Execution.ScriptExecutionIdentity,System.ReadOnlyMemory{System.Byte},System.Threading.CancellationToken)
title: ScriptExecutionSupervisor.ExchangeAuditionAsync
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: ff4e308842c8bdf617124a76e46b82b5d8116bea3800ed3a6be150edc94f4d5a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `identity`:** The exact authenticated execution generation.

**Parameter `operation`:** The operation byte and asset identity.

**Parameter `cancellationToken`:** Cancels the exchange and revokes a failed connection.

## Returns

The detached audition state, or null after revocation.
