---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d202a20bdac6022b677527356c94ffe78573bb46c5032d3da70f1fb82951b20c
symbol: engine:Inno.Audio:T:Inno.Audio.AudioMixerBusState
title: AudioMixerBusState
kind: api
owners:
- Inno.Audio
apiSurface: source-clr
sourceFingerprint: 354436e2b674ce8698951f4900efec97be4e0b073ab3f6bbf48d34571b0d3194
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** The stable bus identifier.

**Parameter `parent`:** The parent bus identifier, or null for the master bus.

**Parameter `volume`:** Current non-negative linear gain.

**Parameter `muted`:** Whether the bus is muted.

**Parameter `paused`:** Whether playback is paused on this bus, including runtime suspension on the master.
