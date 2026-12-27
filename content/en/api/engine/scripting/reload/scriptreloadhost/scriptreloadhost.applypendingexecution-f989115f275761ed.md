---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f989115f275761edf910de4efc32ebe7748ec6d8f2d19598ed40c19d2f7e36bc
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptReloadHost.ApplyPendingExecution(Inno.Scripting.Reload.ScriptExecutionSession,Inno.Scripting.Compiler.ScriptCompilationResult)
title: ScriptReloadHost.ApplyPendingExecution
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: b3224a8928ce9378bd94d9a2fa3ad2a035220f83bdbbbe91692279c79587831a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `session`:** The published Play session bound to this project.

**Parameter `compilation`:** The exact completed result returned by `M:Inno.Scripting.Reload.ScriptReloadHost.TryCompilePending(System.Threading.Tasks.Task{Inno.Scripting.Compiler.ScriptCompilationResult}@)`.

## Returns

The publication outcome. Revisit a preparing candidate at the next owner boundary.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The session belongs to another project, has a conflicting preparation or cannot publish the requested generation.

**Exception `T:System.OperationCanceledException`:** The current request was canceled before publication.
