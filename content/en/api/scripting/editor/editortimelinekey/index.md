---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.298d197828b24f0c19a3d147fc3ac2d1bd1b7e099779d424ac2f6c51c12843b7
symbol: scripting:Inno.Editor.Core:T:InnoEditor.Core.EditorTimelineKey
title: EditorTimelineKey
kind: api
owners:
- Inno.Editor.Core
apiSurface: editor-script
sourceFingerprint: a80bb829120011dcfe7a6353f267408043e69725d10f200d33090e3dfb88b915
apiScope: Editor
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
