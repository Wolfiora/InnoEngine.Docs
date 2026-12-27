---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.38ae355c9ee96478abe430092802565728d451d334b6421b489a9804062981d8
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.IEditorModules
title: IEditorModules
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 68abda72f65a936b8d679d1daa8ad959071d19df06e89295f6edc3d385e74e93
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

A request made from `T:InnoEditor.Interactions.EditorModule` start callbacks starts a registered target module on demand and records it as a dependency of the caller. Dependencies start before, update before and stop after their dependents. A module retrieved during start may be cached until the caller's stop callback; stopped instances are discarded and a later start uses new instances. Quarantined modules are unavailable.
