---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c554f6277f33f7d569bc9c548a2a9d80d6b4362e2c79afaa3746005e35ad08f8
symbol: engine:Inno.Animation:M:Inno.Animation.AnimationControllerPlayback.GetDominantMotion(System.Double,System.Double,System.Double@,System.Double@,System.Double@)
title: AnimationControllerPlayback.GetDominantMotion
kind: api
owners:
- Inno.Animation
apiSurface: source-clr
sourceFingerprint: 298a135a70bab7903abca73545cc7ec33a7a2d6a03177a253a01badbed7f2b08
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `startOffset`:** The finite nonnegative offset in controller seconds from the start of the step.

**Parameter `endOffset`:** The finite end offset in controller seconds, no earlier than the start offset.

**Parameter `start`:** Receives the motion's elapsed seconds at the start, including completed loops.

**Parameter `end`:** Receives the elapsed seconds for the same motion at the end of its dominance window.

**Parameter `coveredUntil`:** Receives the earlier of the requested end offset and the next dominance boundary.

## Returns

The authored motion borrowed for this evaluation, or null when there is no motion.

## Exceptions

**Exception `T:System.ArgumentOutOfRangeException`:** The start offset is negative, the end precedes the start, or either offset is non-finite.
