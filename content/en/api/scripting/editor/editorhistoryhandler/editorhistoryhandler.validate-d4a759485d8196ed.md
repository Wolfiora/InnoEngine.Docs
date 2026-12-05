---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d4a759485d8196edce47f0f0a3fd5eff5665b5473fa0976d3a662d86d5974a3f
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorHistoryHandler.Validate(InnoEditor.Interactions.EditorHistoryChange)
title: EditorHistoryHandler.Validate
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: c27376f788e207a252b98c83e4134e5b254ae0dfc2fc66475a5934b0b09a9941
apiScope: Editor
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
