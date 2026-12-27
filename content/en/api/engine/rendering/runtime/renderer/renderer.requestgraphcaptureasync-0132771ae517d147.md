---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0132771ae517d147aa1b97c7b7c64fb31e70efe687c977181ff7565b8eaf21b5
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.Renderer.RequestGraphCaptureAsync
title: Renderer.RequestGraphCaptureAsync
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: 26601735aba2c837a7353549fa931182768714e728434a308a4d91ebb928eb2d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Returns

The detached compilation snapshot, including a rejected compilation when it produces no graph. Requests made before the same compilation share one capture. Submission failure faults the task. The task is canceled if the runtime retires before capture.
