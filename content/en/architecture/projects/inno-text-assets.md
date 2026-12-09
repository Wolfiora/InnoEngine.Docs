---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-text-assets
symbol: project:Inno.Text.Assets
title: Inno.Text.Assets
kind: project
owners:
- Inno.Text.Assets
sourceFingerprint: 88dbe821b29b3c1359a3e0c1d0562acebe41ba5bf51d10c8cde683b44f3e1514
contracts: []
outdatedFor: 1841ae7d35ea013dfdb3ebb63f446ae6ca814484201b4029251dca77523d354f

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Import OpenType containers into compact runtime metadata and immutable encoded font data.
outdated: false
---
# Inno.Text.Assets

`FontImporter`, registered as `inno.text.font`, integrates `.ttf`, `.otf`, `.ttc` and `.otc` sources with the existing asset pipeline. Runtime scripts consume `FontAsset`; they do not reference this authoring project.

## Import contract

Import reads the supplied source bytes, validates an sfnt/OpenType signature or a collection header and stages two artifacts: `runtime` metadata and the original encoded `font-data`. Collection count must be positive, at most 65,535, and fit in the supplied header. Truncated or unrecognized containers fail with `InvalidDataException`.

Header acceptance does not validate every font table or guarantee that the native backend will accept a face. Runtime loading remains a separate failure boundary. The importer does not invent a blank fallback face when input is invalid.

Artifact writes observe cancellation through the pipeline's writer. The enclosing asset transaction owns publication, identity, Missing transitions and deployment. Runtime loads use committed artifacts instead of rereading mutable project source files.

## Use and reference

Place a supported source under the project's assets, let normal import complete and resolve its `FontAsset` inside the asset execution scope. Follow [shape text and rasterize glyphs](../../manual/text/shape-text.md) after the artifact is available.

[FontImporter members](../../api/engine/text/assets/index.md) include the supported extension list and protected import implementation.
