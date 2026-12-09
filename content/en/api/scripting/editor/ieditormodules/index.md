---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.38ae355c9ee96478abe430092802565728d451d334b6421b489a9804062981d8
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.IEditorModules
title: IEditorModules
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 900fcff3d7a4ada2ed00ea378eb93141e2c07f137d3ca2109de1f87745aa8378
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

During startup, a module becomes available when its start callback returns successfully. During shutdown, remaining started modules stay available through their stop callback. Quarantined modules are unavailable.
