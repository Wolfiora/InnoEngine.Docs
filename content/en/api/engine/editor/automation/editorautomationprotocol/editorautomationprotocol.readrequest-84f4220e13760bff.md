---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.84f4220e13760bffa599843729a468b356d395a9fde5994dcb0df5f1ac64f180
symbol: engine:Inno.Editor.Automation:M:Inno.Editor.Automation.EditorAutomationProtocol.ReadRequest(System.ReadOnlySpan{System.Byte})
title: EditorAutomationProtocol.ReadRequest
kind: api
owners:
- Inno.Editor.Automation
apiSurface: source-clr
sourceFingerprint: 70d87307e890beb1c2a62d3e67c4bdd6ad1acbffd970546b5b67e1fa03443dcb
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `utf8`:** Borrowed UTF-8 bytes within the protocol size limit.

## Returns

Independently owned request values safe to queue to the Editor owner thread.

## Exceptions

**Exception `T:System.Text.Json.JsonException`:** A field is unknown, duplicated, malformed or incompatible with the protocol declaration.
