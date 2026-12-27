---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.34228744cbe9a73dc3f877737579076891f9b7df9bbfef7144c8d945cad9a3e2
symbol: engine:Inno.Audio.Runtime:M:Inno.Audio.Runtime.AudioModule.SuspendOutput
title: AudioModule.SuspendOutput
kind: api
owners:
- Inno.Audio.Runtime
apiSurface: source-clr
sourceFingerprint: d1ea49aa959c1f90602c37ccb0b707de33d3b12a4034dd1595a730b43ebfc895
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Returns

A lease released on the audio owner thread. Output remains suspended while the application is suspended or another lease is active.

## Remarks

A release rejected by the device reports pending retirement and retains the lease for retry.
