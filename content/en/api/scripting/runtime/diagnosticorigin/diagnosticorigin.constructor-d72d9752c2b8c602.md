---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d72d9752c2b8c602e0552d34b402a1baf345a686678c42ac1d58bb606b0a133a
symbol: scripting:Inno.Core.Diagnostics:M:InnoEngine.Diagnostics.DiagnosticOrigin.#ctor(System.String,System.Int64,System.Guid,System.Collections.Generic.IEnumerable{System.Guid},System.String,System.String)
title: DiagnosticOrigin.Constructor
kind: api
owners:
- Inno.Core.Diagnostics
apiSurface: editor-script
sourceFingerprint: bc8902d71a68fb02205683d0ae67c27da2f919e15df5aec23bc0d6cf9ef81f23
apiScope: Runtime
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
