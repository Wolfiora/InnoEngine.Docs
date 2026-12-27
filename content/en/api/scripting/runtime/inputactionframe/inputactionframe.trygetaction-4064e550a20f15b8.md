---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4064e550a20f15b89adf0b75ebf81d941605ba5ce53bb6e6025b8cf9e8341d80
symbol: scripting:Inno.Input:M:InnoEngine.Input.InputActionFrame.TryGetAction(System.String,InnoEngine.Input.InputActionState@)
title: InputActionFrame.TryGetAction
kind: api
owners:
- Inno.Input
apiSurface: editor-script
sourceFingerprint: 51604e556274dcffceca0c4dbb0253e1463261cd5b57cbe1faed5c7b6a6bd4b3
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `actionID`:** The case-sensitive ID declared in the active profile.

**Parameter `state`:** The action state, or the default value if the action is unavailable.

## Returns

Whether the active profile declared the action, including actions in disabled maps.
