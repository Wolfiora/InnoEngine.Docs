---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.612e5af8f723be39a98cffc87494409baf6c37b10743a116d1855d8560b3e2a7
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorShortcutArguments.Capture(Inno.Editor.Interactions.EditorShortcutContext)
title: EditorShortcutArguments.Capture
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 030380ad0fda670b44013808105e6a0f4dc1d7cb81d5b00cc05c4e55e0482e36
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** Borrowed explicit target, ordered selection and interaction area; no execution is requested by capture itself.

## Returns

A value matching the action argument contract, or null when the surface cannot supply one. The router consumes the value within this synchronous operation and does not retain it across frames.
