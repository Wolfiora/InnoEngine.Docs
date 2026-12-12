---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9ac20b1ac4c474f34d9f420a48d8df4dd5392d91a9dbd36692b4fc484cefff2a
symbol: engine:Inno.Animation:M:Inno.Animation.AnimationControllerStatus.#ctor(System.Guid,System.Double,System.Guid,System.Guid,System.Single)
title: AnimationControllerStatus.Constructor
kind: api
owners:
- Inno.Animation
apiSurface: source-clr
sourceFingerprint: 87bb06cfe3de5e0ca7376e264b1aff5374e494871ac8e9a765333f16a48514f2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `state`:** The active source state.

**Parameter `stateSeconds`:** Playback time in the source state after its speed is applied.

**Parameter `destinationState`:** The destination of the active transition, or an empty ID between transitions.

**Parameter `transition`:** The active transition ID, or an empty ID between transitions.

**Parameter `transitionProgress`:** Normalized elapsed time of the current transition.
