---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ce4fedf60433df5817aeb9383a8dc52671b637164aa7cda74679135b32ac6414
symbol: engine:Inno.Editor.Automation:M:Inno.Editor.Automation.EditorAutomationDispatcher.Dispatch(Inno.Editor.Automation.EditorAutomationRequest,System.Threading.CancellationToken)
title: EditorAutomationDispatcher.Dispatch
kind: api
owners:
- Inno.Editor.Automation
apiSurface: source-clr
sourceFingerprint: 3d1c5d1ba0a82dff18a0866aef74799e1afc64a4a7e5cb3dcff39d80da0e77f4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `request`:** Owned decoded input whose version, session and request identity are revalidated.

**Parameter `cancellationToken`:** Cancels execution; cancellation of an update rolls back the client's whole pending edit.

## Returns

The shared action result, a query snapshot or a structured rejection. An action that finishes on a later Editor frame reports `Running`; use `M:Inno.Editor.Automation.EditorAutomationDispatcher.DispatchAsync(Inno.Editor.Automation.EditorAutomationRequest,System.Threading.CancellationToken)` to receive its final outcome.
