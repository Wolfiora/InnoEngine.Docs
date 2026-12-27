---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.36322697815cb47b281132ed2ad3810b3dc5ae548b702951799211c29d855dd6
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSession.TrySubmitStep(System.Int32,System.Func{System.ReadOnlyMemory{System.Byte}},Inno.Scripting.Execution.ScriptExecutionViewports)
title: ScriptExecutionSession.TrySubmitStep
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: a0977c2cd3e1b0c9ca8ab53abf6614a4d23116f51a7c1136855294e90c496c00
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `frames`:** Number of fixed steps in this submission.

**Parameter `input`:** Captures input only when the channel can accept the step.

**Parameter `viewports`:** Requested output extents.

## Returns

False while another sample, inspection or checkpoint holds the world.
