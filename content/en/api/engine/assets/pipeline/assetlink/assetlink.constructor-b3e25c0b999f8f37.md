---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b3e25c0b999f8f370db4290c6c7aa98cd46f80962f7fcb5377b747bec376c55f
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.AssetLink.#ctor(System.String,System.String,System.Guid,System.Boolean,System.Boolean)
title: AssetLink.Constructor
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: a520ef1cbccaf346ea6ad775dc657c0d43c6ceeb17bb93836b01e4541d510fd8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `source`:** Asset declaring the dependency.

**Parameter `target`:** Current path or the last known path for an unresolved reference.

**Parameter `targetID`:** Persistent destination for runtime references, empty for source dependencies.

**Parameter `isImport`:** Whether the source is consumed by the importer.

**Parameter `isMissing`:** Whether the import source or referenced runtime identity is missing.
