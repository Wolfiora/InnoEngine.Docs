---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cdcd33cb8eede6fec464f9de7392b85c3eeea06867624c5a8b0823af6960c5ae
symbol: engine:Inno.Editor.Application:M:Inno.Editor.Application.EditorProductSession.Open(Inno.Editor.Application.EditorHostOptions,Inno.Core.Execution.LifetimeScope,System.Threading.CancellationToken)
title: EditorProductSession.Open
kind: api
owners:
- Inno.Editor.Application
apiSurface: source-clr
sourceFingerprint: 0de30393cb648c6cd8b0b52b13053c1ded333e195a4cc360ec6c1bc0aaca7bd3
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `options`:** Product-selected engine, session, script, and service composition.

**Parameter `resources`:** Empty dedicated scope that remains caller-owned until construction succeeds. Ownership then transfers to the returned product; when startup fails, the caller retains the scope and must retire it.

**Parameter `cancellationToken`:** Cancels startup before ownership is transferred to the returned session.

## Returns

The active session that now owns the supplied lifetime scope.

## Exceptions

**Exception `T:System.TimeoutException`:** The project is already owned by another editor.

**Exception `T:System.OperationCanceledException`:** Startup was canceled.
