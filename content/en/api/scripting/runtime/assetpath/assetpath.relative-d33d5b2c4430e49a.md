---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d33d5b2c4430e49ac8a25d202b4734399e3c255a8efea84aee1efb0fbc602f6f
symbol: scripting:Inno.Assets:M:InnoEngine.Assets.AssetPath.Relative(System.String,System.String)
title: AssetPath.Relative
kind: api
owners:
- Inno.Assets
apiSurface: editor-script
sourceFingerprint: efedf3a50300206c0da664cadb2c9bbe3b2adafa66ba02f0246df7d5ebda90cd
apiScope: Runtime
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
