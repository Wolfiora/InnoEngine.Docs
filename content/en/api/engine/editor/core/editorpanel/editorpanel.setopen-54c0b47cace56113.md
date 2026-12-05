---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.54c0b47cace56113e7f797b5fd674d6a48db1315e2e77b867e77c1c8a41d3a95
symbol: engine:Inno.Editor.Core:M:Inno.Editor.Core.EditorPanel.SetOpen(System.Boolean)
title: EditorPanel.SetOpen
kind: api
owners:
- Inno.Editor.Core
apiSurface: source-clr
sourceFingerprint: 8c86e009b1e413e44f1dcdca42f02a4e00989ee24bd8653c3786c9c229a97dac
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `open`:** Whether to open the panel at the next lifecycle boundary.

## Exceptions

**Exception `T:Inno.Core.Execution.RetirementPendingException`:** A previous open interval has not finished closing.

## Remarks

Called on the Editor owner thread. Authors request visibility through Editor actions. Initial restored visibility can be assigned before attachment. A close request immediately prevents drawing.
