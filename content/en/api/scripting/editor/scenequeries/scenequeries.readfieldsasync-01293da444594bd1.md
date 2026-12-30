---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.01293da444594bd1691161f407be66d9ce2fe3caf9dd850da5fd446fe503cad5
symbol: scripting:Inno.Editor.Scene:M:InnoEditor.Scene.SceneQueries.ReadFieldsAsync(InnoEditor.Scene.SceneSelectionMatch,System.Collections.Generic.IReadOnlyList{System.String},System.Threading.CancellationToken)
title: SceneQueries.ReadFieldsAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: 4cabc3101d702d1434cde1110695c557d676c755b40bf6a768b5313dc9772857
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `selection`:** Match produced by this client for the current selection.

**Parameter `names`:** Unique, case-sensitive serialized property names. Request one to one thousand names.

**Parameter `cancellationToken`:** Cancels waiting and prevents further page requests.

## Returns

Samples keyed by name. Inspect the read and write permissions before using each field. A missing field, retired match or changed selection fails the read.
