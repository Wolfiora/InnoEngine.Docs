---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cef0d33bc82359e0f344b6d34d4ac4f2937046a75dd039976b79d3265f8b526c
symbol: engine:Inno.Editor.Project:M:Inno.Editor.Project.EditorProject.UseRuntimeContentPackAsync``1(System.Func{System.String,System.Threading.CancellationToken,System.Threading.Tasks.Task{``0}},System.Threading.CancellationToken)
title: EditorProject.UseRuntimeContentPackAsync
kind: api
owners:
- Inno.Editor.Project
apiSurface: source-clr
sourceFingerprint: a0422533e98dd478f4bbfa48a51cb31253487b6d4aa05695748645e6fa950db1
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TResult`:** The result of consuming the pack.

## Parameters

**Parameter `consume`:** Copies the immutable pack into the candidate's own leased generation directory. The path remains borrowed until this callback completes.

**Parameter `cancellationToken`:** Cancels preparation or copying.

## Returns

The result returned by the candidate owner.

## Remarks

Start on the project owner thread. Await completion before replacing or disposing the project.
