---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bfe3531fc5ac060c4b545198009c540a320353f109d1ebb20319700fd303eca1
symbol: engine:Inno.Scripting.Execution.Contracts:T:Inno.Scripting.Execution.ScriptExecutionReceipt
title: ScriptExecutionReceipt
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 647e0958528731614fee0e908e66997d7060b42c7091a2f6f5d2d343e6878348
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
