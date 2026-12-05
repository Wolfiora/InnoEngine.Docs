---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.379b0e277df47681d29e7a9370aa93aab45f2ac9c606c884ebd43b66ba2faec6
symbol: scripting:Inno.Editor.PlayMode:M:InnoEditor.PlayMode.EditorPreviewSnapshot.#ctor(System.Guid,System.Guid,InnoEditor.Interactions.EditorObjectReference,InnoEditor.Interactions.EditorObjectReference,System.Boolean,System.Boolean,System.String,System.String,System.String,System.Boolean,InnoEditor.PlayMode.EditorPreviewCaptureState,System.String,System.String,System.Int32,System.UInt64)
title: EditorPreviewSnapshot.Constructor
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: editor-script
sourceFingerprint: be36a27d0b95806148105773629bdebfc3df3ef0ebe5337fed94c4ce8224ca83
apiScope: Editor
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
