---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f80a990779d34996e770f55c7fa16256d9cfba252534e60b4b750097b4656778
symbol: engine:Inno.Editor.Audio:M:Inno.Editor.Audio.AudioInspectionModule.OnStop(Inno.Editor.Interactions.EditorContext)
title: AudioInspectionModule.OnStop
kind: api
owners:
- Inno.Editor.Audio
apiSurface: source-clr
sourceFingerprint: 163356ac33aa0374ab335dcb86e648d410a54e32a2efb946257cf707162448f3
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The shared editor context for the runtime being stopped.

## Remarks

This includes partial startup compensation. Pending retirement must throw RetirementPendingException and preserve unfinished ownership; completed steps must be idempotent across retries.
