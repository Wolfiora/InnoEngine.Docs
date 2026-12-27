---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.af88b31d42044758511dabe5546e579b908f78776fd7023eefeb039ffac892b3
symbol: engine:Inno.Core.IO:M:Inno.Core.IO.CurrentUserDirectory.Ensure(System.String)
title: CurrentUserDirectory.Ensure
kind: api
owners:
- Inno.Core.IO
apiSurface: source-clr
sourceFingerprint: 9c5dfd2ef42aa769a54f4ce909bb1ed40fefbc508060c4fcd296581e1d158ed8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `path`:** Dedicated directory path. Its ancestors must already belong to a trusted location selected by the caller.

## Returns

The absolute directory path. The caller retains ownership of content and its eventual cleanup.

## Exceptions

**Exception `T:System.IO.IOException`:** The final directory is a symbolic link or the filesystem cannot establish the requested access.

**Exception `T:System.UnauthorizedAccessException`:** The current identity cannot create or restrict the directory.
