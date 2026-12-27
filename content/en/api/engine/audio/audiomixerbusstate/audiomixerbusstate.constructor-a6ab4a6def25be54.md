---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a6ab4a6def25be54db9c98384a6df15469070ae576be25018e8d884ef088c298
symbol: engine:Inno.Audio:M:Inno.Audio.AudioMixerBusState.#ctor(Inno.Audio.AudioBusID,System.Nullable{Inno.Audio.AudioBusID},System.Single,System.Boolean,System.Boolean)
title: AudioMixerBusState.Constructor
kind: api
owners:
- Inno.Audio
apiSurface: source-clr
sourceFingerprint: 36cf2c66b43f99165de983c41b40533673f612bedf22139cd1ef5fd102833b75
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
