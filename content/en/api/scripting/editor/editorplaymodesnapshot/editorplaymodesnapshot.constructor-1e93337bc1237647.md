---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1e93337bc1237647305307f1d7775e3ec989eab8c80570c68e2d3aab56101df6
symbol: scripting:Inno.Editor.PlayMode:M:InnoEditor.PlayMode.EditorPlayModeSnapshot.#ctor(InnoEditor.PlayMode.EditorPlayModeState,System.Boolean,System.Int64,System.String,System.Nullable{System.Int32},System.Collections.Generic.IReadOnlyList{InnoEditor.Interactions.EditorObjectReference},System.UInt64)
title: EditorPlayModeSnapshot.Constructor
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: editor-script
sourceFingerprint: 7a13367fcd77a0fce36c56389c749d0c621e7c90ac3366e99a58a32a2dc9c3fa
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `state`:** The current transition state.

**Parameter `paused`:** Whether the playing session holds its frames.

**Parameter `frameCount`:** The number of frames simulated by the active session.

**Parameter `failure`:** The most recent transition or simulation failure, or `null`.

**Parameter `randomSeed`:** The seed of the active session's random stream, or `null` without a session.

**Parameter `scenes`:** Exact references of the loaded Play scenes; pass them to scene queries and runtime actions.

**Parameter `outputGeneration`:** The current renderer-owned Game View output generation, or zero while unavailable.
