---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4d782018e4e8e0030a5315ce32169538a9cd25fab25d3ceb39987f2235e185f1
symbol: engine:Inno.Editor.Rendering:M:Inno.Editor.Rendering.EditorShaderCompilation.RequestDraft(System.Guid,Inno.Core.Collections.GraphDocument,System.UInt64,Inno.Rendering.Assets.RenderShaderVariant)
title: EditorShaderCompilation.RequestDraft
kind: api
owners:
- Inno.Editor.Rendering
apiSurface: source-clr
sourceFingerprint: 4f79f5fa74484070e0bf0d233247690fb0ede72d328ead903b4c3a813fce879a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `documentID`:** Preview owner identity, independent of canonical artifact lookup.

**Parameter `graph`:** Current draft, never modified or retained.

**Parameter `revision`:** Monotonic draft revision, including Undo/Redo.

**Parameter `variant`:** Exact static keyword selection.

## Returns

Preview-only state and artifact; calling this method cannot publish to Scene/Game.
