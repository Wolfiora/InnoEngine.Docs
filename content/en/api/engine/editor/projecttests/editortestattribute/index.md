---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e1c3ca5fcc14f9859414995c89248a626202975d47fee79a5330f3c616cb8fa0
symbol: engine:Inno.Editor.ProjectTests:T:Inno.Editor.ProjectTests.EditorTestAttribute
title: EditorTestAttribute
kind: api
owners:
- Inno.Editor.ProjectTests
apiSurface: source-clr
sourceFingerprint: 727bac19b56d4a7546dc64ebb37f82a1f5347a0b4c7a76e1958ce57ee728ee71
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The declaring class and method must not contain unbound generic parameters. A static method needs no instance. An instance method requires a concrete class with a public parameterless constructor. The method must be synchronous, takes no parameters or one `T:Inno.Editor.ProjectTests.EditorTestContext`, returns `void` and fails by throwing. Async methods, including `async` `void`, are invalid. Invalid declarations are reported as failed tests and are not invoked.
