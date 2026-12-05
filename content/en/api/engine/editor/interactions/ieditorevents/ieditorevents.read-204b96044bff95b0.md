---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.204b96044bff95b05e2489283c558caf7ca98aa38e7dc4a5ca391bdc47585765
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorEvents.Read(System.Int64,System.Collections.Generic.IReadOnlyCollection{System.String},System.Int32)
title: IEditorEvents.Read
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: c802cbea79d80ac74dcd7907cfe22e0b79d1268318d6c185024982aeff4ccc90
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `after`:** The last cursor already observed; zero reads from the oldest retained event.

**Parameter `kinds`:** The event families to return; empty returns every family.

**Parameter `count`:** The maximum number of events to return, from one through one thousand.

## Returns

The matching events, the next cursor and whether older events were discarded.
