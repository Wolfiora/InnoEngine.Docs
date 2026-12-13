---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5b6352fbae697db8adc7384216a89e9617dcbd7860155d1cf8ed312b87542327
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSupervisor.StageCompilationAsync(Inno.Scripting.Execution.ScriptExecutionIdentity,System.String,Inno.Scripting.Compiler.ScriptCompilationResult,System.Threading.CancellationToken)
title: ScriptExecutionSupervisor.StageCompilationAsync
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 3062a9b92f748dc1c56425483ca5757418d34fcb9df287b05aecbd3e20922f91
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

**Parameter `cancellationToken`:** Cancels preparation and retires the candidate.

## Returns

True when the loaded candidate is ready for publication.
