---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ed47fd0854a29d3bae7103186e537f9c9aab813eec090bb30db28b2f06ba3a16
symbol: engine:Inno.Editor.Automation:M:Inno.Editor.Automation.EditorAutomationSessions.Discover(System.String)
title: EditorAutomationSessions.Discover
kind: api
owners:
- Inno.Editor.Automation
apiSurface: source-clr
sourceFingerprint: 085ec0e3fea95cbc411be3637b740afad2119da0d3167865890f81fbca4c9abc
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `directory`:** Explicit discovery directory, normally defaultDirectory; it is not created by this query.

## Returns

Valid record snapshots in session-identity order. Unreadable, damaged and stale-format records are omitted. Callers must handshake before displaying a session as connectable.
