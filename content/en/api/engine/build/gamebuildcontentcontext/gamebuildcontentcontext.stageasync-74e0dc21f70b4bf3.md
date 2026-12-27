---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.74e0dc21f70b4bf38a539a70629878ed7a797bae4d07a484cea6e940ca8ff5b2
symbol: engine:Inno.Build:M:Inno.Build.GameBuildContentContext.StageAsync(Inno.Build.IGameContentCompiler,System.String,System.Threading.Tasks.Task,System.Threading.CancellationToken)
title: GameBuildContentContext.StageAsync
kind: api
owners:
- Inno.Build
apiSurface: source-clr
sourceFingerprint: 80820a8c78fe21e285fe721cd8cf0c0d1c13e4ed78b2cacb49909a1d0bc6d549
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `compiler`:** The compiler bound to this operation's target.

**Parameter `rawContent`:** The operation-owned directory containing the exported runtime content.

**Parameter `rawContentReady`:** The export operation, or a completed task when the export has already finished.

**Parameter `cancellationToken`:** Cancels compilation and staging before publication.

## Returns

An operation completing only after the target content has been merged.
