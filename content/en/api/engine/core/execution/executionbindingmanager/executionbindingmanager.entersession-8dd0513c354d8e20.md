---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8dd0513c354d8e208ce73dc29c2f5c4963df5caecb559921abe4b32d24d1f357
symbol: engine:Inno.Core.Execution:M:Inno.Core.Execution.ExecutionBindingManager.EnterSession(System.Threading.CancellationToken)
title: ExecutionBindingManager.EnterSession
kind: api
owners:
- Inno.Core.Execution
apiSurface: source-clr
sourceFingerprint: f56b03c57d9e1268c30c4146158b356b8e30399cf3e7f104e820acd843ee5018
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `cancellationToken`:** A unique token cancelled when the session retires, including while callers still hold scopes.

## Returns

A strict last-in-first-out scope that restores the previous session.

## Exceptions

**Exception `T:System.ArgumentException`:** The session supplied a token that cannot be cancelled.

**Exception `T:System.OperationCanceledException`:** The session has already retired.
