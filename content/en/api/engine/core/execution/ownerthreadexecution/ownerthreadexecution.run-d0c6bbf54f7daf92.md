---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d0c6bbf54f7daf92ace7d235e542ac94186583e14ea69078ee447dba6474cfb2
symbol: engine:Inno.Core.Execution:M:Inno.Core.Execution.OwnerThreadExecution.Run``1(System.Func{System.Threading.Tasks.Task{``0}})
title: OwnerThreadExecution.Run
kind: api
owners:
- Inno.Core.Execution
apiSurface: source-clr
sourceFingerprint: eac62ff69445880a5389f5bbc19249b524bf853ac7e27bae9505c4a2d969db35
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TResult`:** The result produced by the operation.

## Parameters

**Parameter `operation`:** Work that owns and retires every task it starts before returning. Async void work is not supported.

## Returns

The completed operation result. Operation failures and cancellation propagate unchanged.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The operation is null.

**Exception `T:System.InvalidOperationException`:** The operation returned a null task.

## Remarks

This is a blocking host boundary. Callback-driven hosts use their platform synchronization context instead. Work that explicitly suppresses context capture is responsible for returning to the owner before accessing thread-affine resources.
