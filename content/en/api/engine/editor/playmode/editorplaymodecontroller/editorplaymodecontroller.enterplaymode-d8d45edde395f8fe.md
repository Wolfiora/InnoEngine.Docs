---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d8d45edde395f8fefda3489aa697de64640c84cda579c8cb35d2cb566836b004
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.EditorPlayModeController.EnterPlayMode(System.Nullable{System.Int32})
title: EditorPlayModeController.EnterPlayMode
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: c11d81ae9fa14c2f5d8f25a69a5350711fece06e32077ff68d64e7cc07ff3acd
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `randomSeed`:** The seed of the Play session's random stream, or null to use the configured session seed policy.

## Returns

`true` when the controller accepted a new request; otherwise, `false`.

## Exceptions

**Exception `T:System.ObjectDisposedException`:** Thrown after the controller has been disposed.
