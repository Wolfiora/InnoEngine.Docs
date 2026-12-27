---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b6cb287d7680d348c9395d0881c2e9df00c3e7480d76a5ff540646ed454de26d
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorActionResult.Pending(System.Threading.Tasks.Task{Inno.Editor.Interactions.EditorActionResult})
title: EditorActionResult.Pending
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: e67acb473664b8b3e279823d22d85712651fdd771bc282cbc5572a12036ad454
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `completion`:** The task producing the final result; it must not produce another running result.

## Returns

A running result that transports wait on until `completion` finishes.

## Remarks

Routed actions translate cancellation and faults into terminal results and publish diagnostics on the Editor owner thread.
