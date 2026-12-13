---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bfdfb2d1d8a4ff72f412878b442e0c379ed44bb40422c1e16508615e850fbd25
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSupervisor.StageCompilationHandoffAsync(Inno.Scripting.Execution.ScriptExecutionIdentity,System.String,Inno.Scripting.Compiler.ScriptCompilationResult,Inno.Scripting.Reload.ScriptExecutionCheckpoint,System.String,System.Threading.CancellationToken)
title: ScriptExecutionSupervisor.StageCompilationHandoffAsync
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: a13a0dd02b9d9d0d34bc8ce480896b23603240052cc55e924af1f3ec5cb123ca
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

**Parameter `checkpoint`:** The source worker's captured world and simulation progress.

**Parameter `contentPackPath`:** The optional immutable runtime content pack named by its SHA-256 identity.

**Parameter `cancellationToken`:** Cancels preparation and retires the candidate.

## Returns

True when the candidate has restored the checkpoint. Its source must still be current at publication.
