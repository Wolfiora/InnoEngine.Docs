---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.09a3b0a4383760f2450ac43fff2cc9cad104e4246648237fd5a0b147e8e7ac9f
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorActionAvailability.Unavailable(System.String)
title: EditorActionAvailability.Unavailable
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: d2ba1b416059ca46de5d7839585e803366fa58f8f5a289817d6c20edea6265f4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `reason`:** The concise refusal reason reported to presentation and automation clients.

## Returns

An Unavailable result carrying `reason`.

## Exceptions

**Exception `T:System.ArgumentException`:** Thrown when `reason` is empty.
