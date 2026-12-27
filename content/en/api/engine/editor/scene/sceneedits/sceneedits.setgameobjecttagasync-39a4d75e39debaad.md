---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.39a4d75e39debaad119680b8df8cb9d8d99537bf47ff792caff23c9d5fd73496
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.SetGameObjectTagAsync(Inno.Editor.Scene.SceneObjectSnapshot,System.String,System.Threading.CancellationToken)
title: SceneEdits.SetGameObjectTagAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 8ef4c6ef638faf2863d8adf25bacef4645be71d53c364fa7348ea2cc2c0120a5
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** The exact object snapshot returned by SceneQueries.

**Parameter `tag`:** The nonblank tag, trimmed before assignment.

**Parameter `cancellationToken`:** Cancels before the owner admits the edit.

## Returns

The owner outcome; an identical tag does not record History.
