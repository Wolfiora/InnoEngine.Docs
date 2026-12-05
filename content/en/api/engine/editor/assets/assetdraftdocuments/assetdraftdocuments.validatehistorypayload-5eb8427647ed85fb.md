---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5eb8427647ed85fbfd3d6ff16424b798b15a73d00ae0dd607f13305479cee5b7
symbol: engine:Inno.Editor.Assets:M:Inno.Editor.Assets.AssetDraftDocuments`1.ValidateHistoryPayload(Inno.Editor.Interactions.EditorHistoryChange)
title: AssetDraftDocuments<TAsset>.ValidateHistoryPayload
kind: api
owners:
- Inno.Editor.Assets
apiSurface: source-clr
sourceFingerprint: 59d51eae4245c14a5bf5c01e17a19378476dc0e4e1e1953cef56cfe7fb1f5df4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `change`:** Borrowed neutral data owned by History.

## Remarks

Runs on the editor owner thread and retains no decoded data. Invalid payloads throw before batch execution.
