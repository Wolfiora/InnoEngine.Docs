---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.88b3109a60c933737b9f1e2220c7eb8a2e519920400af6aaddcc56f10e5aade4
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.EditorViewportInputs.Register(System.String,System.Action{Inno.Core.Events.Event},System.Func{Inno.Core.Input.TextInputRequest},System.Func{System.Collections.Generic.IReadOnlyList{System.Guid}})
title: EditorViewportInputs.Register
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: 47dee40c5bde3034d62ddbe5af2fc8cbfb33ba4f56a8fbd3d43618e714e45080
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `viewportID`:** The rendering identity owned by this session.

**Parameter `deliver`:** Receives admitted neutral events synchronously on the owner thread.

**Parameter `readTextInput`:** Reads the session's current text-entry lease.

**Parameter `readConnectedGamepads`:** Reads devices already connected to the source so virtual input cannot claim a physical device identity.

## Returns

A lease that removes routing and releases held input before returning.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The identity is registered, being registered or retiring, or the calling thread is wrong.

**Exception `T:System.ObjectDisposedException`:** The host has disposed its input endpoints.
