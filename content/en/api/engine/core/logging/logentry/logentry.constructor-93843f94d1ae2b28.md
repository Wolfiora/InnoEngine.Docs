---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.93843f94d1ae2b2841a724bf61b6e3bd3d3dc75ca65ac9e3461f345d2fcfd839
symbol: engine:Inno.Core.Logging:M:Inno.Core.Logging.LogEntry.#ctor(Inno.Core.Logging.LogLevel,System.Nullable{Inno.Extensibility.Modules.AssemblyDomain},System.Nullable{Inno.Extensibility.Modules.AssemblyScope},System.String,System.String,System.String,System.Int32,System.String,Inno.Core.Logging.LogSessionID)
title: LogEntry.Constructor
kind: api
owners:
- Inno.Core.Logging
apiSurface: source-clr
sourceFingerprint: 7fb03fde6ac69e4133bab94d9de5fe54e31ef11de0e5f7a2abaf30095b7716f8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `level`:** The severity of the log message.

**Parameter `domain`:** The explicitly resolved assembly ownership domain, if available.

**Parameter `scope`:** The explicitly resolved runtime or editor scope, if available.

**Parameter `category`:** The log category, typically the declaring type name.

**Parameter `message`:** The rendered log message text.

**Parameter `file`:** The source file name when available.

**Parameter `line`:** The source line number when available.

**Parameter `stackTrace`:** The captured managed stack trace, or an empty string when no trace is available.

**Parameter `sessionID`:** The isolated runtime session that produced the entry, or `P:Inno.Core.Logging.LogSessionID.none` for process-level work.
