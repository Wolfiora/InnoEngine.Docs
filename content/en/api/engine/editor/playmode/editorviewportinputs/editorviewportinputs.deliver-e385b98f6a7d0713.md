---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e385b98f6a7d0713a59f932ba7bc0f7f2505cf4358d72dab629779ad5b159360
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.EditorViewportInputs.Deliver(System.String,System.Guid,System.UInt64,Inno.Core.Events.Event)
title: EditorViewportInputs.Deliver
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: 046fadb209a8c78261486024752e4bcfeebef148f6eecdbdfa732f40041f5d87
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `viewportID`:** The rendering identity of the target session.

**Parameter `clientID`:** The action client that currently owns virtual focus.

**Parameter `generation`:** The generation obtained from the target query.

**Parameter `evnt`:** The neutral input event; the session consumes it at its next frame boundary.

## Returns

`true` when the client owns focus and the endpoint received the event.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The calling thread is wrong.

## Remarks

Virtual input requires explicit focus ownership. Presentation focus takes priority and releases virtual ownership.
