---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9c2137fe2f1deeffa4d581f7caeda34fcce39f1d2621dc423877913994a9aa46
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorTextAnalysisCache.Update(Inno.Editor.Interactions.IEditorInteractionHost,Inno.Editor.Core.EditorTextSnapshot)
title: EditorTextAnalysisCache.Update
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: a804e97f4d155176187a52071023bd4167110def67d89ec0fab7544b63a4c5b9
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `interactions`:** The workspace that owns the current provider.

**Parameter `snapshot`:** The current revision, or null to clear the cache.

## Returns

True if the cache was updated; false if its previous output remains current.
