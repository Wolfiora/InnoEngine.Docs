---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2e818adf4d0a824cbed0064197bce4438beea4d58c4c18273c17847102da9809
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.ReplyWithOutputAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionRenderedFrame,Inno.Scripting.Execution.ScriptExecutionTextInput,System.Boolean,System.Threading.CancellationToken)
title: ScriptExecutionFrame.ReplyWithOutputAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: f2759868833638ae7b95257301d10a534892b5ab304c8f96b429a8654d24a90c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The authenticated connection to the launching Editor.

**Parameter `output`:** The next ready image, or null when rendering has no completed output.

**Parameter `textInput`:** Current text input request, or null to release any previous control.

**Parameter `changed`:** Whether the Play scene hierarchy requires a new presentation snapshot.

**Parameter `cancellationToken`:** Cancels the reply.

## Returns

Completion after transferring the response and any image bytes.
