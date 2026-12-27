---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0ea95207c790813381be96eab403b84794c9553bf34ed973d2d52e5868be2abc
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneQueries.PickSceneAsync(System.Guid,System.Int64,System.String,System.UInt64,System.UInt64,System.Single,System.Single,System.Threading.CancellationToken)
title: SceneQueries.PickSceneAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: d02cb972a6979b9e1902fbf5edb8a9dc56a5259f5343b0e8f148bba4fd48146d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `sessionID`:** The displayed image's execution session.

**Parameter `generation`:** The worker that produced the image.

**Parameter `viewportID`:** The logical Scene output.

**Parameter `resourceEpoch`:** The image resource generation.

**Parameter `sequence`:** The transferred image sequence.

**Parameter `x`:** Horizontal fraction from the content's left edge.

**Parameter `y`:** Vertical fraction from the content's top edge.

**Parameter `cancellationToken`:** Cancels waiting without interrupting an admitted exchange.

## Returns

A stale result preserves selection. A current image returns the exact hit or null for empty space.
