---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7d6f177bb8f537d69d48d8a24299e60e72fa8858d2ef9fbf6a408c15fc5f2095
symbol: engine:Inno.UI.Runtime:T:Inno.UI.Runtime.UIRenderSurface
title: UIRenderSurface
kind: api
owners:
- Inno.UI.Runtime
apiSurface: source-clr
sourceFingerprint: 68007377f46ba9b3bb00287bf2b0b89f65c5be8448df8fddcfbef6569a89830f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The host creates and closes this surface on the UI owner thread. It submits frames in capture order to one render consumer, with a resource namespace distinct from every other surface and lifetime. The host supplies the routed input and source-to-target mapping for the current view.
