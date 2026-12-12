---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e71896ced191a4fc325d2e2ecb4b73d44f381dcfde4fa72707b59f6076e31fb5
symbol: engine:Inno.Editor.Core:T:Inno.Editor.Core.EditorTimelineKey
title: EditorTimelineKey
kind: api
owners:
- Inno.Editor.Core
apiSurface: source-clr
sourceFingerprint: e6c232350dcbfabf68a9afc8c1749aef00ef267b7cf18c01fb3ed1b44eb9f4d6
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
