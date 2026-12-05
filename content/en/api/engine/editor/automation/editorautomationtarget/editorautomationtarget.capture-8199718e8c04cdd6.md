---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8199718e8c04cdd679853973d14989b6cf09d795895a62ed7a61e76745a9bf8f
symbol: engine:Inno.Editor.Automation:M:Inno.Editor.Automation.EditorAutomationTarget.Capture(Inno.Editor.Interactions.EditorObjectReference,System.Guid)
title: EditorAutomationTarget.Capture
kind: api
owners:
- Inno.Editor.Automation
apiSurface: source-clr
sourceFingerprint: 708c10f3ff82a2d1c80932c294af7c2d176c95c36257667e43d758a60fe87001
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `reference`:** The current session's reference; no live object is retained.

**Parameter `sessionID`:** The non-empty session identity that issued the reference.

## Returns

A caller-owned address bound to the issuing session.

## Exceptions

**Exception `T:System.ArgumentException`:** The session identity is empty.
