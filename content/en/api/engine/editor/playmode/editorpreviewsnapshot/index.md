---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.077df1c2cde9c2a9a9e988928c9ad9f9e9bb903b48a2b15120dba9f3f9fa232b
symbol: engine:Inno.Editor.PlayMode:T:Inno.Editor.PlayMode.EditorPreviewSnapshot
title: EditorPreviewSnapshot
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: 0ec142fdedd101155fd4152c6358ce37a09f83a09984cd81cbe17393dd204c14
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** The preview identity, valid only in its workspace and lifetime.

**Parameter `clientID`:** The action client authorized to change or stop this preview.

**Parameter `source`:** The editing scene from which the copy was created.

**Parameter `scene`:** The isolated runtime scene, addressed in its own identity domain.

**Parameter `paused`:** Whether only explicit step actions advance simulation.

**Parameter `retiring`:** Whether dispatch has stopped while owned work and resources finish retiring.

**Parameter `name`:** The current name of the isolated scene, copied for presentation and automation.

**Parameter `failure`:** A neutral failure explanation, or null while healthy.

**Parameter `renderFailure`:** The latest output failure, separate from simulation health.

**Parameter `outputReady`:** Whether the latest output has a completed presentation texture.

**Parameter `captureState`:** The state of the latest PNG capture requested for this preview.

**Parameter `capturePath`:** The absolute PNG destination of the latest capture, or null before any capture.

**Parameter `captureFailure`:** The latest capture failure, or null unless the capture failed.

**Parameter `randomSeed`:** The seed of the preview session's random stream; pass it to preview/start to reproduce the run.

**Parameter `outputGeneration`:** The current renderer-owned output generation, or zero while the output is unavailable.
