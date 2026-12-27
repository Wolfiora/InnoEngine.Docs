---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1239129b07fa3a76b3055c91ab72b36387c22e357f96055aa40f757eb7189076
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionWorker.Run(System.Guid,System.Action{Inno.Scripting.Execution.ScriptExecutionIdentity,Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionChannel,System.Threading.CancellationToken},System.Threading.CancellationToken)
title: ScriptExecutionWorker.Run
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 3944175818cf0500d6e8c448ce68a4f5d4575442e493ef7afbf99fcce792ddd8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `productBuildID`:** The build identity of this installed product entry.

**Parameter `serve`:** The caller-thread callback that receives the identity, control channel, independent recovery channel and cancellation. Both authenticated connections belong to this generation and close after the callback returns.

**Parameter `cancellationToken`:** Cancels startup and worker service.
