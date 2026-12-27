---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.fd90297a90e3a6621035ea7393ca2f17cad3983842489b0a32bcd7f73819fa1a
symbol: engine:Inno.Assets.Pipeline:T:Inno.Assets.Pipeline.AssetLink
title: AssetLink
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: 299f9866268f3ab33be54845b934862a5e81e94f61217f2b6a31f7bb70596ccc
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
