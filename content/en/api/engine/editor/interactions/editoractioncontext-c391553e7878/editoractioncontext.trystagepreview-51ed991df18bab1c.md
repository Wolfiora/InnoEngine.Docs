---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.51ed991df18bab1c48dba93df35c8023672edb1e3d9eb47b151a5eccfd1b1687
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorActionContext.TryStagePreview(System.String,System.Threading.CancellationToken@)
title: EditorActionContext.TryStagePreview
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 740a8de747f3c98b22476e5f25ae02b36751eb6f489bbccdc2fb75169271e983
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `key`:** Stable identity of the property set within this action and its ordered targets.

**Parameter `cancellationToken`:** Canceled on commit, rollback or retirement. Use only to scope temporary presentation.

## Returns

False outside the executing gesture, after a mutation, or if its preview identity has changed.

## Remarks

Call during execution only. Preview updates must leave the authoritative state unchanged. The last successful request runs again with an empty operation identity and normal history admission.
