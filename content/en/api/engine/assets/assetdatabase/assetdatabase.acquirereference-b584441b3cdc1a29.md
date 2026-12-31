---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b584441b3cdc1a292beb6293ee477df1abbc5eee7b59933f8791dd64b74096d1
symbol: engine:Inno.Assets:M:Inno.Assets.AssetDatabase.AcquireReference(System.Guid,System.Guid,System.Type)
title: AssetDatabase.AcquireReference
kind: api
owners:
- Inno.Assets
apiSurface: source-clr
sourceFingerprint: dcaec76e4ba3789d68aef83e0dbcef54c64c6856f10d5c75598e16c322d7a62c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `persistentID`:** The referenced asset identity in this database.

**Parameter `stableTypeID`:** The concrete asset type recorded with the reference.

**Parameter `expectedType`:** The declared type of the destination.

## Returns

A lease on the canonical asset. Dispose it when the operation ends. Load the asset by identity before releasing the lease if a committed property needs session-long residency.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** The reference is outside the deployed catalog or its type does not match.

**Exception `T:System.InvalidOperationException`:** The caller is outside the database owner thread.

**Exception `T:System.ObjectDisposedException`:** The database has been disposed.
