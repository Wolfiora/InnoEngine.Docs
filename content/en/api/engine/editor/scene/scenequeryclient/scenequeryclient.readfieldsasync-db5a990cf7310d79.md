---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.db5a990cf7310d79bbe141db62316f3e05db8141676901158eccf2622cb3b76d
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneQueryClient.ReadFieldsAsync(Inno.Editor.Scene.SceneSelectionMatch,System.Collections.Generic.IReadOnlyList{System.String},System.Threading.CancellationToken)
title: SceneQueryClient.ReadFieldsAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: effe9b7fc5a2df036a199ab9b838ed9c382d1e0654b656f2d9bad7f0d07f298f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `selection`:** Match produced by this client for the current selection.

**Parameter `names`:** Unique, case-sensitive serialized property names. Request one to one thousand names.

**Parameter `cancellationToken`:** Cancels waiting and prevents further page requests.

## Returns

Samples keyed by name. Inspect the read and write permissions before using each field. A missing field, retired match or changed selection fails the read.
