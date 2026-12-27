---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.41fa4b554f94c07ba97e7682079a798c277e22e17a94dbd72102b7769836cef8
symbol: engine:Inno.Audio.Runtime:M:Inno.Audio.Runtime.AudioBackend.#ctor(System.Func{Inno.Core.Diagnostics.IDiagnosticReporter,Inno.Audio.IAudioDevice},System.Func{Inno.Audio.IAudioDevice},Inno.Audio.Runtime.AudioRuntimeOptions,Inno.Audio.AudioProjectSettings,System.Func{System.IDisposable},Inno.Core.Diagnostics.IDiagnosticReporter)
title: AudioBackend.Constructor
kind: api
owners:
- Inno.Audio.Runtime
apiSurface: source-clr
sourceFingerprint: b1206cb4aec8bf131c928a979ba430c64187250c7b740044216d7d295b8d67b2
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
