---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.fd2c3e58d063fc0baab251be5cc7a9368f438d6049519e06cca8d04d1842d5ae
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorActionClient.Dispose
title: EditorActionClient.Dispose
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: f2cf8cb9d5a42c58775fb98d5f9a34f4f55160b299650acf633a1b4039337f0b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Exceptions

**Exception `T:System.InvalidOperationException`:** Rollback faulted history, or the call is outside the workspace owner thread.

**Exception `T:Inno.Core.Execution.RetirementPendingException`:** An executing callback, blocked rollback or pending feature retirement retains this client for an explicit disposal retry.
