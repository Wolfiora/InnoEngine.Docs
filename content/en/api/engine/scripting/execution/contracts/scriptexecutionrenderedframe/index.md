---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.41753cd74182d5aea1f37cbaf189ccdbafa9101b81a5e4f27c4292a2fa24d3d6
symbol: engine:Inno.Scripting.Execution.Contracts:T:Inno.Scripting.Execution.ScriptExecutionRenderedFrame
title: ScriptExecutionRenderedFrame
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 9b60bcedd0372a8b0f7ad209360555e48f025240a7b9eac9b22cdc435858f936
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `identity`:** The authenticated generation that rendered the image.

**Parameter `frameNumber`:** The one-based frame sequence within the generation.

**Parameter `width`:** The image width in pixels.

**Parameter `height`:** The image height in pixels.

**Parameter `pixels`:** Top-down, tightly packed sRGB RGBA8 bytes. The producer owns this memory until transfer completes.
