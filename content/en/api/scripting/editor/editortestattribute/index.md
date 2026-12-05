---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.59da4c969cfbed7ab9fe1e2497492f9a4c043e92540d180dd7a411f292fffe6d
symbol: scripting:Inno.Editor.ProjectTests:T:InnoEditor.PlayMode.EditorTestAttribute
title: EditorTestAttribute
kind: api
owners:
- Inno.Editor.ProjectTests
apiSurface: editor-script
sourceFingerprint: c18fbfb5ce36e093e02bb7b0eebc3459d5e28d2db8a57ab54a026c3663bcf049
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The declaring class and method must not contain unbound generic parameters. A static method needs no instance. An instance method requires a concrete class with a public parameterless constructor. The method must be synchronous, takes no parameters or one `T:InnoEditor.PlayMode.EditorTestContext`, returns `void` and fails by throwing. Async methods, including `async``void`, are invalid. Invalid declarations are reported as failed tests and are not invoked.
