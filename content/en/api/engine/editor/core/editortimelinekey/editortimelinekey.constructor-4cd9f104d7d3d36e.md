---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4cd9f104d7d3d36e28e44db5a8af215e0094170cfb9010eee62632d810179dd9
symbol: engine:Inno.Editor.Core:M:Inno.Editor.Core.EditorTimelineKey.#ctor(System.Guid,System.Int32,System.Nullable{System.Int32})
title: EditorTimelineKey.Constructor
kind: api
owners:
- Inno.Editor.Core
apiSurface: source-clr
sourceFingerprint: b547fdb4a7ddd33e67553ef8e8845ec12c6dcfaf564fcacf316964ab1e510662
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** The stable, non-empty key identity within the timeline.

**Parameter `frame`:** The zero-based frame of the key.

**Parameter `spanEndFrameExclusive`:** The first frame outside the displayed span, or null to omit the span. Use the timeline's frame count for a span that extends through the final frame.
