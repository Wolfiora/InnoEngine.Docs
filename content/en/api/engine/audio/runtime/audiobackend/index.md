---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1cc381c85ea6f75a316d32e9bf2906e6afbebfde115cdac2af6536dd76e87c0b
symbol: engine:Inno.Audio.Runtime:T:Inno.Audio.Runtime.AudioBackend
title: AudioBackend
kind: api
owners:
- Inno.Audio.Runtime
apiSurface: source-clr
sourceFingerprint: e7e2cc73b4689afc1650cf5d5dace2e506f7b49a74201bfb1bbf3508adb0efa9
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `createDevice`:** Acquires the initial device with a session reporter.

**Parameter `recover`:** Creates a replacement after device loss.

**Parameter `options`:** Explicit playback and decoding limits. When omitted, the session uses its project settings.

**Parameter `settings`:** Initial mixer, master volume and default playback limits supplied by the project.

**Parameter `register`:** Registers the active session and returns a token released when playback stops.

**Parameter `reporter`:** Optional host-owned diagnostic destination.
