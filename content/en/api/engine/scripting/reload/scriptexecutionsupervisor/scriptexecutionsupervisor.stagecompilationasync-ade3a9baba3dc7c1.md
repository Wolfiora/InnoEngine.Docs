---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ade3a9baba3dc7c187d964e858073bf8ff0b05e644b6d87f1ad8f35f77c3dd70
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSupervisor.StageCompilationAsync(Inno.Scripting.Execution.ScriptExecutionIdentity,System.String,Inno.Scripting.Compiler.ScriptCompilationResult,Inno.Scripting.Execution.ScriptExecutionSceneSet,System.String,System.Threading.CancellationToken)
title: ScriptExecutionSupervisor.StageCompilationAsync
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 0d5423b9661a10c25d80879df204ce78a12b7ad636716bbd91378678f067e9e8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `identity`:** The candidate's product, session and generation.

**Parameter `projectDirectory`:** The project directory shared with this worker launch.

**Parameter `compilation`:** The successful compiler result whose artifact fingerprints must match.

**Parameter `sceneSet`:** The detached scene set that must be restored before publication.

**Parameter `contentPackPath`:** The optional immutable runtime content pack named by its SHA-256 identity.

**Parameter `cancellationToken`:** Cancels preparation and retires the candidate.

## Returns

True when the candidate has completed all requested preparation.
