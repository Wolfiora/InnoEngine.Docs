---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.77f3c05ac5cd5ea3221c8a509f0536b1a6a4de5e516c04a2e426b345a5753605
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorHistoryHandler.Validate(Inno.Editor.Interactions.EditorHistoryChange)
title: EditorHistoryHandler.Validate
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: d23ab8bf8229dbf90b8bfbe55ff82c2d87a2f1f4cc81c7f17dc3bc3a3e7a96ce
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `change`:** Borrowed neutral data. Read and validate it without retaining it or requiring its target to exist.

## Remarks

Runs synchronously on the history owner thread. Throw when data or its protocol is unavailable. Do not mutate domain state or allocate persistent resources. Earlier batch steps may create targets. Object existence and current editability belong to Query immediately before each step.
