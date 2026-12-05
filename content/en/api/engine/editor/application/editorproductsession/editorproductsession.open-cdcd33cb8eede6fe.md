---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cdcd33cb8eede6fec464f9de7392b85c3eeea06867624c5a8b0823af6960c5ae
symbol: engine:Inno.Editor.Application:M:Inno.Editor.Application.EditorProductSession.Open(Inno.Editor.Application.EditorHostOptions,Inno.Core.Execution.LifetimeScope,System.Threading.CancellationToken)
title: EditorProductSession.Open
kind: api
owners:
- Inno.Editor.Application
apiSurface: source-clr
sourceFingerprint: 4321443ff26096eabab77fe047d83cda3e6c463c68be05bf8c4af638b5fb2242
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `options`:** Product-selected engine, session, script, and service composition.

**Parameter `resources`:** Empty dedicated scope that remains caller-owned until this method returns successfully. Ownership then transfers to the returned product; when startup fails, the caller retains the scope and must retire it.

**Parameter `cancellationToken`:** Cancels startup before ownership is transferred to the returned session.

## Returns

The product session that owns all successfully created common services.

## Exceptions

**Exception `T:System.TimeoutException`:** The project is already owned by another editor.

**Exception `T:System.OperationCanceledException`:** Startup was canceled.
