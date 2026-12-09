---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6c0508d9b45d9f34f99aaf9779bc5633210f35441fc5283c1dd388e74b3c96cc
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorModule.Stop(InnoEditor.Interactions.EditorContext)
title: EditorModule.Stop
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 55638e54087db1d0b4ba93057afb2c99539845194d34e4f89dfa569d55d10f2a
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The shared editor context for the runtime being stopped.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `context` is `null`.

**Exception `T:System.ObjectDisposedException`:** Thrown after the module has been disposed.

**Exception `T:Inno.Core.Execution.RetirementPendingException`:** Live work still depends on this module. Its owner must retain it and retry Stop before disposal.

## Remarks

Also compensates a partially failed Start. Completed stops are idempotent; pending stops may be retried.
