---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3428d7a9c768006816236018e99453f661cf90aa31eaefee476d88d024d320be
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.EditorPlayModeController.Step(System.Int32)
title: EditorPlayModeController.Step
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: a0898842856d2fb5d6587bbf66447fc674012cc8778a95cff6054c823efc6c51
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `frames`:** The positive number of frames to simulate.

## Returns

`true` when the session remained playing after every requested frame.

## Exceptions

**Exception `T:System.ArgumentOutOfRangeException`:** `frames` is not positive.
