---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.095a9d2bd26a1d8b795823ba96b876f1cf86fd453f8f10684c95188c7d893078
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.SetActiveSceneAsync(Inno.Editor.Scene.SceneObjectSnapshot,System.Threading.CancellationToken)
title: SceneEdits.SetActiveSceneAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 29dd44a8a76a5a77c40711c38af2617d13d286ca391a89e17b0f4562b4022e31
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** The exact scene snapshot returned by `T:Inno.Editor.Scene.SceneQueries`.

**Parameter `cancellationToken`:** Cancels before the owner admits the edit.

## Returns

The workspace outcome; changing the active scene does not edit the document.
