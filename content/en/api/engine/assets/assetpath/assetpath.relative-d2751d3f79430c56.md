---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d2751d3f79430c56f166218dd0cccb926ea6da3213295557757bc09aebbc92f2
symbol: engine:Inno.Assets:M:Inno.Assets.AssetPath.Relative(System.String,System.String)
title: AssetPath.Relative
kind: api
owners:
- Inno.Assets
apiSurface: source-clr
sourceFingerprint: 2388a8ebe72cc613015f3c9ff30547dfabe9660ac574ac3ea09a9ab2f3155663
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `localPath`:** A sibling file or descendant path without a drive or traversal segments.

**Parameter `sourceFile`:** Canonical script location supplied by the compiler. Omit this argument at the call site.

## Returns

A path in the same source and directory as the calling script, resolved at compilation.

## Exceptions

**Exception `T:System.ArgumentException`:** The supplied path is rooted or contains traversal segments.

**Exception `T:System.InvalidOperationException`:** The compiler did not supply a canonical script location.
