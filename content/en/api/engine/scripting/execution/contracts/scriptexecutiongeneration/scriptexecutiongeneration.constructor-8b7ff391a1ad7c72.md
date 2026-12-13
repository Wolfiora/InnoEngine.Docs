---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8b7ff391a1ad7c72c282e75c96c2a31d76d2f3cc633532695f29b5652f114fb8
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionGeneration.#ctor(System.String,System.Guid,System.Collections.Generic.IReadOnlyDictionary{System.String,System.String},System.Collections.Generic.IReadOnlyList{Inno.Scripting.Execution.ScriptExecutionModule},System.String)
title: ScriptExecutionGeneration.Constructor
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 842ccbf7e74cdf9b5d3828a8fff32bf0487c8eb9330f86c66e7844f7e210d683
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `revision`:** The compiler's content key for this closure.

**Parameter `directoryID`:** The process-owned directory claim carrying the closure.

**Parameter `artifacts`:** The relative artifact names and SHA-256 fingerprints.

**Parameter `modules`:** The ordered module graph consuming the closure.

**Parameter `contentPack`:** The runtime content pack included in the artifact inventory, or null for a generation without deployed assets.
