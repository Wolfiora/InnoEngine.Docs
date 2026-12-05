---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1e2649763293be574edf8ed50ed4cba214c030015a52c187e5ddfa1cdb897967
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorActionClient.Dispose
title: EditorActionClient.Dispose
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: ee0da444b30c5c84c3293d849e9f538644d3c1c7340fb4dfc5f907307261facc
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Exceptions

**Exception `T:System.InvalidOperationException`:** Rollback faulted history, or the call is outside the workspace owner thread.

**Exception `T:Inno.Core.Execution.RetirementPendingException`:** An executing callback, blocked rollback or pending feature retirement retains this client for an explicit disposal retry.
