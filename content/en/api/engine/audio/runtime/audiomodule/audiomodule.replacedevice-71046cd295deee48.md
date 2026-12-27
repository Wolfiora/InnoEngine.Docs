---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.71046cd295deee487a1ba908f6adee48c3af3703696da6891e8eee90825787db
symbol: engine:Inno.Audio.Runtime:M:Inno.Audio.Runtime.AudioModule.ReplaceDevice(Inno.Audio.IAudioDevice)
title: AudioModule.ReplaceDevice
kind: api
owners:
- Inno.Audio.Runtime
apiSurface: source-clr
sourceFingerprint: 637eecd5189b6757e8bab98958496c948ee8d372f800b2f699c79a258b6a01f2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `replacement`:** Initialized replacement device, consumed on success and disposed if preparation fails.

## Exceptions

**Exception `T:System.AggregateException`:** Retirement failed after publication preparation; the generation gate is Faulted and the host must restart.

**Exception `T:Inno.Core.Execution.RetirementTimeoutException`:** Old or candidate work did not drain before its deadline. Both owners remain retained and the host must restart.
