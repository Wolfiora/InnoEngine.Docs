---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b0a6542d7f73580128ce251df01727617b8f7a42fd0e7a73457b593483a2536f
symbol: engine:Inno.Animation:M:Inno.Animation.AnimationControllerPlayback.TrySampleExtension(System.String,Inno.Animation.AnimationExtensionKey@)
title: AnimationControllerPlayback.TrySampleExtension
kind: api
owners:
- Inno.Animation
apiSurface: source-clr
sourceFingerprint: 0abb81ad7ccb1f52a3f65506d202ce14c4b2ba9e3b45aa2fb26af36a61719ee3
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
