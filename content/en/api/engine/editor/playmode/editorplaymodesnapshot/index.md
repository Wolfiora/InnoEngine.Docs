---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.60361d043673afbe11753c9ea3e250c28d49a74f034b7024b3659017571f9b0a
symbol: engine:Inno.Editor.PlayMode:T:Inno.Editor.PlayMode.EditorPlayModeSnapshot
title: EditorPlayModeSnapshot
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: d9870492a50f1dbb7a5ef6bca5f79ee6119678bc368b0668026fda6af0ec45df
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
