---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cb52de2b5c0909e92c4350ec51905a7f3bf30c493ee77ea28245bfcd733949ca
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSession.BeginPropertyEdit
title: ScriptExecutionSession.BeginPropertyEdit
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 8f17d41992aab567075fd426fd8306902e241b3f893a984cec6ca0fd7b5f9af1
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Returns

An owner-thread scope. Release after the final write or rollback has been acknowledged.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The world cannot start a running property edit at this boundary.
