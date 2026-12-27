---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.818bf5764fee1cf512db953518e7c8ae9d4fdcaf5d451f2a1f6cecba9b9fd34e
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionHierarchy.TryGetChanges(System.Int64,Inno.Scripting.Execution.ScriptExecutionSceneTarget,System.Collections.Immutable.ImmutableArray{Inno.Scripting.Execution.ScriptExecutionHierarchyObject}@,System.Boolean@)
title: ScriptExecutionHierarchy.TryGetChanges
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: d9a5d45aa73ed074f82106fa090f821198d0d420737a035fb0b598a42ff05124
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `previous`:** Previous publication sequence in the same generation.

**Parameter `scene`:** Exact scene address.

**Parameter `objects`:** Only new or changed object records.

**Parameter `reordered`:** Whether to reconcile the ordered list of object identities.

## Returns

False when a complete baseline is required.
