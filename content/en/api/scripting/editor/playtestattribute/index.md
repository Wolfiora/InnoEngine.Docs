---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b8258b9d196ef4604009c28c3820b36586d06ee8a0390bebc3c82102312a98d5
symbol: scripting:Inno.Editor.ProjectTests:T:InnoEditor.PlayMode.PlayTestAttribute
title: PlayTestAttribute
kind: api
owners:
- Inno.Editor.ProjectTests
apiSurface: editor-script
sourceFingerprint: d7a30146d2f059a9036a6f8af668a324dd2f278b72c8bdb110b3861e9606e63d
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The declaring class and method must not contain unbound generic parameters. A static method needs no instance. An instance method requires a concrete class with a public parameterless constructor. The method must be synchronous, takes one `T:InnoEditor.PlayMode.PlayTestContext`, returns `void` and fails by throwing. Async methods, including `async``void`, are invalid. Invalid declarations are reported as failed tests and are not invoked.
