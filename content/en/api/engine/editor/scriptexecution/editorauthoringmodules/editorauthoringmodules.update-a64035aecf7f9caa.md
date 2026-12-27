---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a64035aecf7f9caac510c7629f0a4fa4ae6f8985532063266db2e59925f4867c
symbol: engine:Inno.Editor.ScriptExecution:M:Inno.Editor.ScriptExecution.EditorAuthoringModules.Update(System.Single,System.Single,System.Boolean,System.Byte[])
title: EditorAuthoringModules.Update
kind: api
owners:
- Inno.Editor.ScriptExecution
apiSurface: source-clr
sourceFingerprint: a924377aee23c5d4978b151649d1442f3821ee5b7f6dbda199ad05f9e4d79b8f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `deltaTime`:** Elapsed editor time in seconds.

**Parameter `totalTime`:** The editor clock in seconds.

**Parameter `isFocused`:** Whether an editor viewport has focus.

**Parameter `reply`:** Result of the previous interaction, or null while the editor is still processing it.

## Returns

The next module interaction or an empty payload when idle.
