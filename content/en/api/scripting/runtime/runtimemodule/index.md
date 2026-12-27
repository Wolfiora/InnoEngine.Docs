---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3698912b721ad76a2eac718c2d07276c370f083f9c75e4feeaa596fa312b0041
symbol: scripting:Inno.Runtime.Contracts:T:InnoEngine.Runtime.RuntimeModule
title: RuntimeModule
kind: api
owners:
- Inno.Runtime.Contracts
apiSurface: editor-script
sourceFingerprint: 6686d15ffba4b06c2cfd05b6d134bf66987725dcfb767ef65d7438d9fa530bd5
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Session modules require a public parameterless constructor. Resolve dependencies during OnStart and retain them only through OnStop. The owner discards stopped instances and starts replacements with a new context. Unsubscribe from events, stop background work and release resources acquired by the module in OnStop.
