---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d750daefd1ba7b40d3c553a527eea9f598ef67f5f8b6b22abc541a9f5344c547
symbol: scripting:Inno.Animation:M:InnoEngine.Animation.AnimationControllerPlayback.TrySampleExtension(System.String,InnoEngine.Animation.AnimationExtensionKey@)
title: AnimationControllerPlayback.TrySampleExtension
kind: api
owners:
- Inno.Animation
apiSurface: editor-script
sourceFingerprint: 2a09bdbb0767989b0bf5841f2d0391c724b1ef0b3e0295b50c0df7885de31f87
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `bindingID`:** The stable binding ID of the extension track.

**Parameter `key`:** Receives the authored key or null when playback precedes its first key.

## Returns

Whether the dominant motion has the requested binding.

## Remarks

At equal weights the destination wins during a transition, and the lower child wins in a blend tree.
