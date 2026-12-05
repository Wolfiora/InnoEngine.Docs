---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.42fe80044e197a1857c32072072983e32b26d56b4f847b22f16d07dd57559d75
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.EditorPlayModeSnapshot.#ctor(Inno.Editor.PlayMode.EditorPlayModeState,System.Boolean,System.Int64,System.String,System.Nullable{System.Int32},System.Collections.Generic.IReadOnlyList{Inno.Editor.Interactions.EditorObjectReference},System.UInt64)
title: EditorPlayModeSnapshot.Constructor
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: 99cdcab613319a11aaca2acecca5e584b27b6ce18e585be37e55bb60a258cd7b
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
