---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.14bbc9bb20faf5630e513c2681f839e61d725eeb97577849a7f42e7e22b46656
symbol: engine:Inno.Scripting.Compiler:M:Inno.Scripting.Compiler.ScriptRoleServer.RunInteractiveAsync(System.Func{System.Int64,System.Byte[],System.Func{System.Byte[],System.Threading.Tasks.Task{System.Byte[]}},System.Threading.CancellationToken,System.Threading.Tasks.Task{System.Byte[]}},System.Threading.CancellationToken)
title: ScriptRoleServer.RunInteractiveAsync
kind: api
owners:
- Inno.Scripting.Compiler
apiSurface: source-clr
sourceFingerprint: 22676649a01ea216900e4e56972eeef59b190c4e4f23017cb037bbb6d0021aa8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `handler`:** Processes a revision and payload. The exchange is valid sequentially within this request's original deadline.

**Parameter `cancellationToken`:** Cancels the server and active request.

## Returns

A task completing when the owner disconnects.
