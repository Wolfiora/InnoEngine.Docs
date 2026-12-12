---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3c8350841c83e9efade9bdddeedd160a9eadd6c4543a083fc03d1a2e3918648e
symbol: engine:Inno.Editor.Assets:M:Inno.Editor.Assets.AssetTextDraftHistory.TryMerge(Inno.Editor.Interactions.EditorHistoryChange,Inno.Editor.Interactions.EditorHistoryChange,Inno.Editor.Interactions.EditorHistoryChange@)
title: AssetTextDraftHistory.TryMerge
kind: api
owners:
- Inno.Editor.Assets
apiSurface: source-clr
sourceFingerprint: 1b78e6b4567da30e192e064b86844351e06a5c8c00f5bdef96174567630d2fcf
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `older`:** The existing older history change.

**Parameter `newer`:** The newly recorded adjacent history change.

**Parameter `merged`:** The independently owned merged change when successful.

## Returns

`true` when `merged` replaces both input changes.
