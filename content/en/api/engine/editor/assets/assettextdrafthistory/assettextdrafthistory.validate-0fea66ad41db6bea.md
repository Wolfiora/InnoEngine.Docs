---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0fea66ad41db6bea167fe080685a87772c78e515f431b069cd805218ee37df59
symbol: engine:Inno.Editor.Assets:M:Inno.Editor.Assets.AssetTextDraftHistory.Validate(Inno.Editor.Interactions.EditorHistoryChange)
title: AssetTextDraftHistory.Validate
kind: api
owners:
- Inno.Editor.Assets
apiSurface: source-clr
sourceFingerprint: 83275cee8f262a2eb203231c92537895cd7a7a6d4409db53345c09f0ec02ddd1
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
