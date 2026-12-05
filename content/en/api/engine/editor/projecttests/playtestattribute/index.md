---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c8089182911db5003948b229af8da6852789ec99a1b45a1e9d731a81dce922d6
symbol: engine:Inno.Editor.ProjectTests:T:Inno.Editor.ProjectTests.PlayTestAttribute
title: PlayTestAttribute
kind: api
owners:
- Inno.Editor.ProjectTests
apiSurface: source-clr
sourceFingerprint: 4ecb0dead89ee1228a311e3ad3c19a60f93046059141fbdb4b2ed06c13533060
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The declaring class and method must not contain unbound generic parameters. A static method needs no instance. An instance method requires a concrete class with a public parameterless constructor. The method must be synchronous, takes one `T:Inno.Editor.ProjectTests.PlayTestContext`, returns `void` and fails by throwing. Async methods, including `async` `void`, are invalid. Invalid declarations are reported as failed tests and are not invoked.
