---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e970d29f34b39f628bc17800bd9e05220ae62fd12f17631670396326085590e9
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorShortcutArguments.Capture(InnoEditor.Interactions.EditorShortcutContext)
title: EditorShortcutArguments.Capture
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: dd8393c28f18f1a8e8a083f25cc4d7d5e2f4d7edd2037991d1be24d8e57b85e0
apiScope: Editor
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
