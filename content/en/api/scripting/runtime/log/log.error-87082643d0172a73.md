---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.87082643d0172a73c0e66bf72a55fd978ac4bf047cf6e16632a8eece35acb613
symbol: scripting:Inno.Core.Logging:M:InnoEngine.Logging.Log.Error(System.String,System.Collections.Generic.IReadOnlyList{System.Object},System.String,System.Int32)
title: Log.Error
kind: api
owners:
- Inno.Core.Logging
apiSurface: editor-script
sourceFingerprint: 2cfba15e9d5d76ed9543142e3728392d2c3440d04824d9a42c36058d68bf44ca
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `message`:** The composite format string.

**Parameter `arguments`:** The composite-format arguments. An empty or null list preserves the message verbatim.

**Parameter `filePath`:** The caller's source file path supplied by the compiler.

**Parameter `lineNumber`:** The caller's source line supplied by the compiler.

## Exceptions

**Exception `T:System.FormatException`:** The composite format string is invalid for the supplied arguments.
