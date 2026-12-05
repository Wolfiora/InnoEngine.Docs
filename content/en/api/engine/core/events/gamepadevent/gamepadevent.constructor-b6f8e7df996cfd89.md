---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b6f8e7df996cfd891d9d59acae57255656240ba7ef67fae7de92334255767d76
symbol: engine:Inno.Core.Events:M:Inno.Core.Events.GamepadEvent.#ctor(System.Guid,Inno.Core.Events.GamepadEventKind,Inno.Core.Input.GamepadControl,System.Double)
title: GamepadEvent.Constructor
kind: api
owners:
- Inno.Core.Events
apiSurface: source-clr
sourceFingerprint: 690231cfbba63802190b77f12554533ac8d9e6f9eaaa4e80c3214469e5b660db
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `connection`:** A nonempty token unique to this physical connection lifetime.

**Parameter `kind`:** Connection, value or disconnection.

**Parameter `control`:** The physical control for value changes.

**Parameter `value`:** Normalized control value, ignored for connection events.
