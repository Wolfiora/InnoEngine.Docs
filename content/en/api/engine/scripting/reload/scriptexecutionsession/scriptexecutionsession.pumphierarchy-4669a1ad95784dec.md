---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4669a1ad95784decec5eef745423fb4b4a63352ed11843f16a4cce3985365d77
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSession.PumpHierarchy
title: ScriptExecutionSession.PumpHierarchy
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 9d49203948adc662e8a4f1ae7091f63ee55cb938f99608c79375754524ceed79
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Exceptions

**Exception `T:System.ObjectDisposedException`:** The execution session has retired.

## Remarks

Call on the Editor owner thread before submitting the next viewport sample. This method does not wait for IPC.
