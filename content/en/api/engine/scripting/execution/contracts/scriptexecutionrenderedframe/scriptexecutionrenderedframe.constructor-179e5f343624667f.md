---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.179e5f343624667f447c4be17a68231dfb796abd06155ed2a3de8932fe26e0a9
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionRenderedFrame.#ctor(Inno.Scripting.Execution.ScriptExecutionIdentity,System.Int64,System.Int32,System.Int32,System.ReadOnlyMemory{System.Byte})
title: ScriptExecutionRenderedFrame.Constructor
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 7e5b9ee2ea7210e20296c24a04c6d50fe226f5b740e682caa6efe516a30f2047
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
