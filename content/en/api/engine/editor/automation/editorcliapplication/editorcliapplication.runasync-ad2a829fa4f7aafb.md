---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ad2a829fa4f7aafbf794db3daa9a3cee91f008faee483cda676bbe0e8bd03b2c
symbol: engine:Inno.Editor.Automation:M:Inno.Editor.Automation.EditorCliApplication.RunAsync(System.String[],System.IO.TextReader,System.IO.TextWriter,System.IO.TextWriter,System.Threading.CancellationToken)
title: EditorCliApplication.RunAsync
kind: api
owners:
- Inno.Editor.Automation
apiSurface: source-clr
sourceFingerprint: e544dd016d5f66259e0f2de4a30a6c76b44d05d538c8604721760ee9704fb74b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `arguments`:** `sessions list` or `attach --session`; attach requires exactly one of `--file`, `--stdio` and `--mcp`.

**Parameter `input`:** Borrowed cancellation-aware line input for stdio requests. Each line is one bounded JSON request.

**Parameter `output`:** Borrowed writer receiving only newline-delimited protocol responses.

**Parameter `error`:** Borrowed writer receiving session announcements and command failures.

**Parameter `cancellationToken`:** Cancels connection and command I/O.

## Returns

Zero for successful requests, one for execution failure, or two for invalid input or cancellation.

## Remarks

This client never saves document changes implicitly. Input may omit session/request identities; supplied identities are preserved and never rebound across sessions.
