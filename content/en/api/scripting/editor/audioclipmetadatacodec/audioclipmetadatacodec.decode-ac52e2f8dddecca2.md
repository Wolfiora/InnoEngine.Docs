---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ac52e2f8dddecca2d8afb4ba636dfbdfafb20f9d9674a5c03d890a8bbafb0848
symbol: scripting:Inno.Audio:M:InnoEngine.Audio.AudioClipMetadataCodec.Decode(System.ReadOnlySpan{System.Byte})
title: AudioClipMetadataCodec.Decode
kind: api
owners:
- Inno.Audio
apiSurface: editor-script
sourceFingerprint: 0b89c78800c89a17339822a6e71e73c6a5442f6ccdd87de263a040cbb1571202
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `payload`:** Complete runtime header bytes.

## Returns

Valid imported audio metadata.

## Exceptions

**Exception `T:System.InvalidOperationException`:** Thrown when the header is truncated, corrupt, or semantically invalid.
