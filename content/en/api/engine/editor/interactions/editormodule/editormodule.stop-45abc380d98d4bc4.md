---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.45abc380d98d4bc4ad457e4482470cdc119ebeceb749543f1ac714522be89922
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorModule.Stop(Inno.Editor.Interactions.EditorContext)
title: EditorModule.Stop
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: b916f359f65692f4d1d474bfbc5eb7b49573601cd300159c6975cd95a5fa7455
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
