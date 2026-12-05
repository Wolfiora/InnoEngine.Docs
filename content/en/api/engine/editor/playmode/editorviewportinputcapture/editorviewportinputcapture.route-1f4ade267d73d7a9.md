---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1f4ade267d73d7a9f160ce7992e3d9bc0fa710faf59062c8a42580d5575fdbfd
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.EditorViewportInputCapture.Route(Inno.Core.Events.Event)
title: EditorViewportInputCapture.Route
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: 2ae27e0b56aafa1895b3d2816f37757a66041f4c533511537be8671ceb9b6a2c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `evnt`:** The original backend-neutral platform event.

## Returns

A routed event or a synthetic focus reset, or null when the viewport must not receive input.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when the event is null.

## Remarks

A globally consumed key, button, focus or close release is not replayed to the game. It returns a new focus-reset event so previously held input is released before simulation. Consumed pointer movement still updates hit-test bounds without reaching the game backend. Device connection lifetimes reach every registered input endpoint; only focused endpoints receive values. Suspension and resumption reach the endpoint even while it has no focus.
