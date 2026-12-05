---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4f3ef5ef6f01fe96a50956298a6ba53188b9eb46af2eb16aaf1b1fbe6b6ae06d
symbol: scripting:Inno.Editor.PlayMode:T:InnoEditor.PlayMode.EditorPlayModeSnapshot
title: EditorPlayModeSnapshot
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: editor-script
sourceFingerprint: 440f9198b1fd6713b842326b35c08eeb40813c63beb96c5a932e295b72a8cbea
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
