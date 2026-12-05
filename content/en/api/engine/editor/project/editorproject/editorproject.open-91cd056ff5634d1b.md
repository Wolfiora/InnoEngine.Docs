---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.91cd056ff5634d1bb08360e3537328e33c730827c134c2861da15cdc6c1725d8
symbol: engine:Inno.Editor.Project:M:Inno.Editor.Project.EditorProject.Open(System.String,Inno.Runtime.EngineHost,System.String,System.Threading.CancellationToken)
title: EditorProject.Open
kind: api
owners:
- Inno.Editor.Project
apiSurface: source-clr
sourceFingerprint: 5a59a6c368bd1265c9a5178e1e7344b8b79b665b1280005c786cec763f2eb2e7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `projectDirectory`:** The project root containing Assets, Plugins and Library.

**Parameter `engineHost`:** The borrowed metadata-configured engine, which must outlive this project.

**Parameter `dotnetHost`:** The explicit SDK executable used by formal script compilation.

**Parameter `cancellationToken`:** Cancels before acquiring project ownership.

## Returns

The independently owned project. Dispose it after sessions and compilation have retired.

## Exceptions

**Exception `T:System.TimeoutException`:** Another editor process already owns this project's write lease.

**Exception `T:System.OperationCanceledException`:** Startup was canceled before ownership transfer.
