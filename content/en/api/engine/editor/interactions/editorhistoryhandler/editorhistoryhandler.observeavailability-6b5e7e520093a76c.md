---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6b5e7e520093a76c3bdcfe3f05bff2540cc2c0ecdbd4396f1275a2693f6871f6
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorHistoryHandler.ObserveAvailability(Inno.Editor.Interactions.EditorHistoryChange)
title: EditorHistoryHandler.ObserveAvailability
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 0b59bc53ade0ac3654e7850d80a33c3a04357c837b86b89cfafcff4fc4dc5582
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `change`:** The borrowed, validated history change. Do not retain it after this call.

## Returns

An optional owner-thread subscription released when the entry leaves the stack top or the handler retires.

## Remarks

Do not wait for results or write domain data. Availability queries can only use inputs already published.
