---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.core.logging.5791799ed731929c
symbol: engine:Inno.Core.Logging:T:Inno.Core.Logging.LogEntry
title: LogEntry
kind: api
owners:
- Inno.Core.Logging
apiSurface: source-clr
sourceFingerprint: 371208313a113c3a2ce8270255f892f4e8d1b7484ccd3eac4a5362129a85e1f5
contracts:
- project.inno-core-logging#delivery-and-ownership-contract

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
aliases: []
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
