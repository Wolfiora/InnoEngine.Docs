---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.932ef3104677db40828c7d78bbabfac6b5696e3f9c0232e490d52ecf8e0781dc
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.EditorPlayModeController.#ctor(Inno.Runtime.EngineHost,Inno.Editor.Scene.IEditorScenePlayMode,Inno.Editor.Scripting.IEditorScriptCompilation,Inno.Editor.Interactions.IEditorHistoryIsolation,Inno.Core.Logging.LogRouter)
title: EditorPlayModeController.Constructor
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: 1df8b774700455bc736505cdab3afda4f6dbb5c0ec0b1afe81f9987417ad1522
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `engineHost`:** The application host that coordinates authoring generation changes.

**Parameter `scenes`:** The scene workspace that supplies detached authoring state for the worker.

**Parameter `scripting`:** The script compilation service that publishes generation readiness.

**Parameter `history`:** The editor history boundary isolated during simulation.

**Parameter `logs`:** The application log router that receives Play Mode lifecycle failures.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when any dependency is `null`.
