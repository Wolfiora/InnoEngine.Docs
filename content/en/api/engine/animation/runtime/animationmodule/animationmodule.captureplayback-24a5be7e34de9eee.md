---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.24a5be7e34de9eeea42bca2437d24227d8b2a815edbb07a98feb1b1a3b58dae2
symbol: engine:Inno.Animation.Runtime:M:Inno.Animation.Runtime.AnimationModule.CapturePlayback(Inno.Core.Serialization.SerializationRegistry,System.Func{System.Guid,Inno.Animation.AnimationTarget},System.Int32)
title: AnimationModule.CapturePlayback
kind: api
owners:
- Inno.Animation.Runtime
apiSurface: source-clr
sourceFingerprint: 3ea332a7e2873e3dc16748e9a6414d3b06c782a409f56a21fa74a2a5b42ffe6a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `serialization`:** The host registry for the current generation.

**Parameter `resolve`:** Resolves an exact persistent destination in this session, returning default when unavailable.

**Parameter `byteLimit`:** The maximum encoded length in bytes.

## Returns

Detached playback bytes including frozen tracks and markers, or empty memory for an idle session.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** The payload exceeds the budget or a destination no longer belongs to this session.

**Exception `T:System.ObjectDisposedException`:** The session has retired.
