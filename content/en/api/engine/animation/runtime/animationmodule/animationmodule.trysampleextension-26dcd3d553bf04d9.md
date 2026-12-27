---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.26dcd3d553bf04d9697028a3c5748a57f6edafc719469b60174b040593736246
symbol: engine:Inno.Animation.Runtime:M:Inno.Animation.Runtime.AnimationModule.TrySampleExtension(Inno.Animation.AnimationPlaybackHandle,System.String,Inno.Animation.AnimationExtensionSegment@)
title: AnimationModule.TrySampleExtension
kind: api
owners:
- Inno.Animation.Runtime
apiSurface: source-clr
sourceFingerprint: 9b9ee820dd0aa77348e4df8e03215a88e63444aaf72bd20c2486ee4007c2b09e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `handle`:** The live controller instance.

**Parameter `bindingID`:** The stable ID of the extension track to read.

**Parameter `segment`:** Receives the interval, borrowed for the current operation.

## Returns

True when the active controller supplies this binding.
