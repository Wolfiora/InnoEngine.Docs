---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.01f93584d471b011329809215bd636a63cafbf7f3430ebb54d354e768dcea942
symbol: engine:Inno.Input.Runtime:M:Inno.Input.Runtime.InputModule.ConnectDevice(System.String)
title: InputModule.ConnectDevice
kind: api
owners:
- Inno.Input.Runtime
apiSurface: source-clr
sourceFingerprint: 4ae40954113ae35f591d35cf0829a823425e88237a4778bc24eb150dbe2a8660
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `typeID`:** A stable, case-sensitive identifier shared by devices exposing the same controls.

## Returns

A connection owned by the provider. Dispose it when the device disconnects or the provider retires.
