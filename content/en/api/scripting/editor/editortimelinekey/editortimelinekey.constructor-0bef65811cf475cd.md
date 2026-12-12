---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0bef65811cf475cd768c5c06330e2651bb709140d26ef6fab3036b5fcac54b7d
symbol: scripting:Inno.Editor.Core:M:InnoEditor.Core.EditorTimelineKey.#ctor(System.Guid,System.Int32,System.Nullable{System.Int32})
title: EditorTimelineKey.Constructor
kind: api
owners:
- Inno.Editor.Core
apiSurface: editor-script
sourceFingerprint: 63c8ecddbe96a9e8cfdbb96d03ce35a0683807bc49a1a97e6d2d98822590a6c7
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
