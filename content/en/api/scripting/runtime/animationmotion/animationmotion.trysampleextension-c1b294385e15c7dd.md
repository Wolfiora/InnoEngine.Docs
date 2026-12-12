---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c1b294385e15c7ddb95fcc99ec4825a71c0d244c2f8f5bf8d76abc3c5d1729c8
symbol: scripting:Inno.Animation:M:InnoEngine.Animation.AnimationMotion.TrySampleExtension(System.String,System.Double,InnoEngine.Animation.AnimationExtensionKey@)
title: AnimationMotion.TrySampleExtension
kind: api
owners:
- Inno.Animation
apiSurface: editor-script
sourceFingerprint: 6811e08751e5444215b09d24846fb321e20aeb2b0290d9294316c775588c1b66
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `bindingID`:** The stable binding identity to sample.

**Parameter `seconds`:** Elapsed time since the motion started.

**Parameter `key`:** Receives the held key, or null before the first key.

## Returns

Whether the motion has the requested extension binding.
