---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1cd93b06b3aa87ab0766e86472d91ed9d67b32aaeebd657acd3d6733718e140b
symbol: engine:Inno.Editor.Scripting:M:Inno.Editor.Scripting.IEditorLiveCompilation.BindExecution(Inno.Scripting.Reload.ScriptExecutionSession)
title: IEditorLiveCompilation.BindExecution
kind: api
owners:
- Inno.Editor.Scripting
apiSurface: source-clr
sourceFingerprint: 2dc89001d8b6be4a2e71dc235e6b0da7416abee60db49e67012657786f258e8b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `session`:** The published world borrowed until the returned registration is released.

## Returns

An owner-thread registration to release before retiring the world.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The supplied session is null.

**Exception `T:System.InvalidOperationException`:** The module is inactive, the world has no published generation or another binding is active.

## Remarks

The module releases any remaining binding when it stops. Releasing an old registration again cannot detach a later binding of the same world.
