---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e204e46e77f14c9962dfa55407d973b6b6dfd4d3ca2aceef7e2c581fd0181a31
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorPanel.SetOpen(System.Boolean)
title: EditorPanel.SetOpen
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 005840d89e5cb7f07479da1e3976c3f4e1f2b99ae30024dbebf3f36911104970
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
