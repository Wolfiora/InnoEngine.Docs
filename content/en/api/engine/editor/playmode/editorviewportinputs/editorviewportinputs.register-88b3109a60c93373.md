---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.88b3109a60c933737b9f1e2220c7eb8a2e519920400af6aaddcc56f10e5aade4
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.EditorViewportInputs.Register(System.String,System.Action{Inno.Core.Events.Event},System.Func{Inno.Core.Input.TextInputRequest},System.Func{System.Collections.Generic.IReadOnlyList{System.Guid}})
title: EditorViewportInputs.Register
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: f4a5bd4f74af5fb7427e00cd869454607d16e62b34d7a9a1f1957bc2f9beee29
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

**Exception `T:System.InvalidOperationException`:** The identity is already registered or the calling thread is wrong.
