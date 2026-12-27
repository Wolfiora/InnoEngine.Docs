---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2e99bbf508fe59fdfff0bea5543c36514a64bd8b2730e9d97fe068cedb63c167
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.Renderer.Submit(Inno.Rendering.Runtime.RenderRequest,System.Boolean,System.String)
title: Renderer.Submit
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: 991e42efae691b938f42488ba47c17e7a0198edec8b05b3aaa92e734a281fbd2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `request`:** The immutable request to record.

**Parameter `replaceQueued`:** Replace the last request with the same target and name in this frame's open queue. Use only for complete output replacements, such as a viewport resized before presentation.

**Parameter `outputID`:** Optional stable output view identity; registered `T:Inno.Rendering.Runtime.IRenderOverlaySource` submissions for this identity are composed over the request's world color before presentation.
