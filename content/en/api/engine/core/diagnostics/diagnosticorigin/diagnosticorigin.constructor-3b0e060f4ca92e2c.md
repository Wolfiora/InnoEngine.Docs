---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3b0e060f4ca92e2cd04ddfaf640c7ab9cc17135dd657a9ef0e347bfd466c3f4c
symbol: engine:Inno.Core.Diagnostics:M:Inno.Core.Diagnostics.DiagnosticOrigin.#ctor(System.String,System.Int64,System.Guid,System.Collections.Generic.IEnumerable{System.Guid},System.String,System.String)
title: DiagnosticOrigin.Constructor
kind: api
owners:
- Inno.Core.Diagnostics
apiSurface: source-clr
sourceFingerprint: 02eec930dbf9315c21e28c64d96e2f33d7632d9ac1fa28572ef46e75b667da06
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `ownerID`:** The module or other diagnostic owner's stable identity.

**Parameter `generation`:** The attempted owner generation, including candidates that never became active.

**Parameter `contributionID`:** The stable identity of the contribution that failed.

**Parameter `relatedTypeIDs`:** Types supplied by that same candidate module; copied and deduplicated.

**Parameter `providerID`:** The owning plugin identity, or null when not provided by a plugin.

**Parameter `inputID`:** The candidate content fingerprint, or null when unavailable.

## Exceptions

**Exception `T:System.ArgumentException`:** An owner or type identity is empty.

**Exception `T:System.ArgumentNullException`:** The related identities are null.

**Exception `T:System.ArgumentOutOfRangeException`:** The generation is negative.
