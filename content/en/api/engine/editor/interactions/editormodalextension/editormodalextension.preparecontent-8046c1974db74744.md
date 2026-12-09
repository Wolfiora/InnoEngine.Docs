---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8046c1974db74744e42643d4814ab421fc713313e22bc00d2c622913e2a8cd5f
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorModalExtension.PrepareContent(Inno.Editor.Interactions.EditorContext,System.Nullable{System.Numerics.Vector2})
title: EditorModalExtension.PrepareContent
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 702f5f06ef12b5ec0cbc4a6f479c0e5adec69d4352c27f340cdfb57846ec346a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The active Editor context on the owner thread.

**Parameter `availableContentSize`:** The current content bounds. Null defers per-frame preparation until a native window has been laid out.

## Returns

The current controls to measure and present, or null when the extension has closed or failed.
