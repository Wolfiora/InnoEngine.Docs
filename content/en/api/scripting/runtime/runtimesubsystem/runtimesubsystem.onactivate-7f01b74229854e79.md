---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7f01b74229854e79f832e21e4fe552e4fd5e59f6359715161fa5710c37b20384
symbol: scripting:Inno.Runtime.Contracts:M:InnoEngine.Runtime.RuntimeSubsystem.OnActivate
title: RuntimeSubsystem.OnActivate
kind: api
owners:
- Inno.Runtime.Contracts
apiSurface: editor-script
sourceFingerprint: 86e1f2658d4c3d2f58e0989d112b22ea437bd67c28a48e554fbefacaf745a63a
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The owner calls this hook once before the first frame. Frame-scoped services become available during their frame callbacks. A failing activation retains its partial resources for the usual retirement path.
