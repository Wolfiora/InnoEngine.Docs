---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.205b50f159447d8122b0f4a92b9678b2996152da0987b875aae8329dba2d02b1
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionReceipt.#ctor(System.Int64,System.Boolean,Inno.Scripting.Execution.ScriptExecutionViewports,Inno.Scripting.Execution.ScriptExecutionTextInput,System.Boolean)
title: ScriptExecutionReceipt.Constructor
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 76804c0c370d2cb7edeee45be32938a3caf759bba064440dbcdb659d97dabd83
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `frame`:** The last completed frame, including frames inherited across reload.

**Parameter `changed`:** Whether the hierarchy changed since the previous receipt.

**Parameter `presentedViewports`:** The most recent ready dimensions, independently for each viewport.

**Parameter `textInput`:** The current text control request, or null to release text input.

**Parameter `presentationPending`:** Whether a paused refresh still needs a presentation attempt, even if an older image is displayed.
