---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.87ec269266a2b46ff6559ec8e869f368d5bcd3c09330cff2145e784a69ccf0b0
symbol: engine:Inno.Core.Diagnostics:M:Inno.Core.Diagnostics.DiagnosticHub.Capture
title: DiagnosticHub.Capture
kind: api
owners:
- Inno.Core.Diagnostics
apiSurface: source-clr
sourceFingerprint: d48cc1989c0aa41942bd141d0c3d40b81ae4ddd18ca061761cef0afda63c8d0a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Returns

A source-ordered snapshot that remains readable after reports are replaced or cleared.

## Remarks

This method is thread-safe. Reports contain neutral values and do not retain producer instances. Capturing does not publish, clear or acknowledge diagnostics.
