---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.59a0d9c4e5decd0c8f871a432e325ccd6dc085f3959bb5572bfcbf1a6ae46160
symbol: scripting:Inno.Core.Logging:M:InnoEngine.Logging.Log.Fatal(System.String,System.Collections.Generic.IReadOnlyList{System.Object},System.String,System.Int32)
title: Log.Fatal
kind: api
owners:
- Inno.Core.Logging
apiSurface: editor-script
sourceFingerprint: 2ea5464d31f544f7dc665157e0e3fde2414858800489d04ef24198cd8f4f6ac9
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
