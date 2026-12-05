---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1a9008812572dbfee1448a84b897f78355bbf72cdb42eba5dc1e288f1775f40d
symbol: engine:Inno.Editor.Automation:M:Inno.Editor.Automation.EditorAutomationDispatcher.DispatchAsync(Inno.Editor.Automation.EditorAutomationRequest,System.Threading.CancellationToken)
title: EditorAutomationDispatcher.DispatchAsync
kind: api
owners:
- Inno.Editor.Automation
apiSurface: source-clr
sourceFingerprint: 85163c5106f76bbabe5a5e79593936e8d8ccce81c2e94ee49f3a7ad1f0ba33b4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `request`:** Owned decoded input whose version, session and request identity are revalidated.

**Parameter `cancellationToken`:** Cancels execution; cancellation of an update rolls back the client's whole pending edit, and cancellation of an action finishing on a later frame ends its wait.

## Returns

A task completed during this call for immediate outcomes, or on the Editor thread during a later frame for actions that wait for Editor work such as rendering. An opened or queried active edit is a successful request; the edit state remains in the response data.
