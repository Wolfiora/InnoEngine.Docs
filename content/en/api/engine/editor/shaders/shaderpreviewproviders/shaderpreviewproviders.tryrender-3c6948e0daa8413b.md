---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3c6948e0daa8413b99cf8636c1eabc3f755d20e752487962e903f9f5e1a6cdda
symbol: engine:Inno.Editor.Shaders:M:Inno.Editor.Shaders.ShaderPreviewProviders.TryRender(Inno.Editor.Shaders.ShaderPreviewContext,Inno.Editor.Rendering.IEditorPreviewService,Inno.Editor.Rendering.EditorPreviewHandle@,System.String@)
title: ShaderPreviewProviders.TryRender
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: 0531627627c2326b0aa0dbbecedf130ffe933346996aa35b94c801dda228d934
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** Isolated preview inputs for the current frame.

**Parameter `previews`:** The rendering host that owns the preview target.

**Parameter `handle`:** Receives a borrow of the current frame's preview when the output is ready.

**Parameter `unavailableReason`:** Receives the reason a preview cannot be selected, or null while its output warms up.

## Returns

True when the isolated preview output is ready to draw.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The preview context or rendering host is null.
