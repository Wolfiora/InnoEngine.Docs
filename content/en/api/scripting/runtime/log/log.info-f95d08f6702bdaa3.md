---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f95d08f6702bdaa3192cf008a4271b5b756056b8364155784786858e83efa30a
symbol: scripting:Inno.Core.Logging:M:InnoEngine.Logging.Log.Info(System.String,System.Collections.Generic.IReadOnlyList{System.Object},System.String,System.Int32)
title: Log.Info
kind: api
owners:
- Inno.Core.Logging
apiSurface: editor-script
sourceFingerprint: b5fb0645759cdcb1850028466189f5902eb8389e16d1d90f5d35abd0b6df8108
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
