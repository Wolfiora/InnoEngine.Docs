---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.04e023768f4cb012092be5527906acb1ab56d266f99fd31ba935c2f85fdc015a
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.SetTransformAsync(Inno.Editor.Scene.SceneObjectSnapshot,Inno.Editor.Scene.SceneTransformAssignment,System.Threading.CancellationToken)
title: SceneEdits.SetTransformAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 009888ccfe9ef1ebd6a6f5f373060e998efe01866507bcd64e6dc67b29e093a9
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** The exact Transform component snapshot returned by SceneQueries.

**Parameter `assignment`:** The channels to change. Null channels keep their current values.

**Parameter `cancellationToken`:** Cancels before the owner admits the edit.

## Returns

The outcome of one reversible transform edit.

## Remarks

World-space assignments require an authoring scene. Play local-space assignments require current property projections.
