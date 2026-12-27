---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f89b26b19b09d5629347f79eeaa28fd298333e85df36bcbb7285d18a131db71d
symbol: engine:Inno.Input:M:Inno.Input.InputActionFrame.TryGetAction(System.String,Inno.Input.InputActionState@)
title: InputActionFrame.TryGetAction
kind: api
owners:
- Inno.Input
apiSurface: source-clr
sourceFingerprint: 7213b27b1d6cc6ef5b94f106b62c60a08f84b3cc3dd4acbdded22e715be23dff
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
