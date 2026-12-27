---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.83373d2c5e285ebc2b978110cd62310a67579fa4561adcfe5efe9b899591134f
symbol: engine:Inno.Editor.Inspection:M:Inno.Editor.Inspection.InspectionMetadata.ReadSiblingValue(System.Object,System.String)
title: InspectionMetadata.ReadSiblingValue
kind: api
owners:
- Inno.Editor.Inspection
apiSurface: source-clr
sourceFingerprint: 70dd5cb2f1550945027c98ec89680150383abf102aee085e37ed44f0fd097d56
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `owner`:** The borrowed inspected instance.

**Parameter `memberName`:** The exact sibling member name.

## Returns

The borrowed value; it must not be retained across generation retirement.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The member is absent, indexed or unreadable.
