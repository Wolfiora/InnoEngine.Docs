---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6c4c8c904ca788f850a7d12237ed5af0fba4127e1e445f0fbbae18f9bc1a369c
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSession.PreservesCheckpoint(System.Guid,System.Int64)
title: ScriptExecutionSession.PreservesCheckpoint
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: a4e5c4a5c079956cce31a3554868e46bd722fa7961cba01405f73072ad74db4a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `sessionID`:** The session that issued the original receipt.

**Parameter `generation`:** The original published generation.

## Returns

Whether the generation lies in the active checkpoint chain. Recovery starts a new chain.
