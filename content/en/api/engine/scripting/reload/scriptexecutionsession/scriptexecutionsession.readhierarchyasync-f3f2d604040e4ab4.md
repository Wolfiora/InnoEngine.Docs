---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f3f2d604040e4ab420cd0aea58b20c8645e7a5059fac199ce483b8514fe1a6dd
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSession.ReadHierarchyAsync(Inno.Scripting.Execution.ScriptExecutionIdentity,System.Threading.CancellationToken)
title: ScriptExecutionSession.ReadHierarchyAsync
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 74abc31a5784457f8844b793565898a0a8cb99b165d054d65a8e2cd534a64596
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `identity`:** The exact generation to read.

**Parameter `cancellationToken`:** Cancels the admission wait. An admitted read drains on the connection.

## Returns

The complete hierarchy after applying any incremental change, or null when unavailable.
