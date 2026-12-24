---
title: PASSTHROUGH Encoding for the Flexible File Version 2 Layout Type
abbrev: PASSTHROUGH Encoding
docname: draft-haynes-nfsv4-flexfiles-v2-passthrough-latest
category: std
date: {DATE}
consensus: false
ipr: trust200902
area: Web and Internet Transport
workgroup: Network File System Version 4
keyword: Internet-Draft
stand_alone: true
pi:
- toc
- sortrefs
- symrefs
- docmapping
- comments
venue:
  group: Network File System Version 4
  type: Working Group
  mail: nfsv4@ietf.org
  arch: https://mailarchive.ietf.org/arch/browse/nfsv4/
  github: loghyr/flexfiles-v2-passthrough
author:
- ins: T. Haynes
  name: Thomas Haynes
  email: loghyr@gmail.com
  org: Hammerspace
normative:
  I-D.haynes-nfsv4-flexfiles-v2:
    title: Parallel NFS (pNFS) Flexible File Layout Version 2
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-10
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-10
    display: BASE
  I-D.haynes-nfsv4-flexfiles-v2-chunks:
    title: Chunk Substrate and Operations for the Flexible File Version 2 Layout
      Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-chunks-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-chunks-00
    display: CHUNKS
  I-D.haynes-nfsv4-flexfiles-v2-encoding-registry:
    title: Encoding Framework and Registry for the Flexible File Version 2 Layout
      Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-encoding-registry-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-encoding-registry-00
    display: ENCODINGS
  I-D.haynes-nfsv4-flexfiles-v2-replicated:
    title: REPLICATED Encoding for the Flexible File Version 2 Layout Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-replicated-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-replicated-00
    display: REPLICATED
  RFC1813: null
  RFC8881: null
informative:
  I-D.haynes-nfsv4-flexfiles-v2-requirements:
    title: Requirements and Rationale for the Flexible File Version 2 Layout
      Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-requirements-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-requirements-00
    display: REQUIREMENTS
  RFC8435: null
submissiontype: IETF

--- abstract

This document specifies the PASSTHROUGH encoding for the Flexible File Version 2 Layout Type.
It is part of a family of specifications extending Parallel NFS
(pNFS), which separates metadata management from data access.

--- note_Note_to_Readers

This is an individual submission and does not reflect Working Group
consensus. Source and discussion information appear above.

--- middle

# Introduction

Parallel NFS (pNFS) separates file metadata management from data
access on storage devices. This document specifies the PASSTHROUGH encoding for the Flexible File Version 2 Layout Type.

The layout and device addressing are specified in
{{I-D.haynes-nfsv4-flexfiles-v2}}. The ordinary NFS data-access
profile is specified in {{Section 7.2.7 of I-D.haynes-nfsv4-flexfiles-v2-chunks}}.
That profile does not require CHUNK operations for PASSTHROUGH.

The encoding framework and registry are specified in
{{I-D.haynes-nfsv4-flexfiles-v2-encoding-registry}}.

# Requirements Language

{::boilerplate bcp14-tagged}

# FFV2_ENCODING_PASSTHROUGH {#sec-encoding-passthrough}

FFV2_ENCODING_PASSTHROUGH is the on-ramp from the flexible file v1 layout ({{RFC8435}})
into the flexible file v2 layout.  A PASSTHROUGH mirror points at the
file's bytes as they exist on the data server, without the
chunk envelope, checksum header, or chunk_guard4 fields that the
encoded types use.  Client I/O against a PASSTHROUGH mirror
uses NFSv3 WRITE / READ ({{RFC1813}}) or NFSv4 READ / WRITE
({{RFC8881}}) directly -- not CHUNK_WRITE / CHUNK_READ.

PASSTHROUGH provides:

-  Replication of data across N data servers, exactly as flexible file v1 layout
   does.  Clients write to every replica; clients read from any
   one.  N-way redundancy tolerates up to N-1 replica losses.
-  Zero encoding compute at the client and zero chunk-metadata
   overhead at the server.  The on-disk format is the file
   itself.
-  Compatibility with files that already exist outside flexible file v2 layout.
   A PASSTHROUGH mirror can be created over an existing
   file without rewriting it.

PASSTHROUGH does NOT provide:

-  Per-chunk integrity.  There is no checksum on the data path.
   Silent corruption is undetectable without out-of-band
   tooling (e.g., comparing checksums across replicas).
-  Chunk-grained repair.  The repair unit is the whole file:
   resilvering picks a trusted replica and replicates it end
   to end to the affected replica(s).
-  The concurrent writer disambiguation that chunk_guard4
   provides for encoded types.

PASSTHROUGH is RECOMMENDED for the assimilation, migration, and
heterogeneous-mirror use cases described in
{{Section 6.1.1 of I-D.haynes-nfsv4-flexfiles-v2}}.  New deployments that do not
need a flexible file v1 layout on-ramp SHOULD use FFV2_ENCODING_REPLICATED for
the integrity guarantees described in
{{Section 3 of I-D.haynes-nfsv4-flexfiles-v2-replicated}}.

# Security Considerations

PASSTHROUGH has no chunk checksum or chunk envelope. The transport
security, coupling, and access-control requirements in {{I-D.haynes-nfsv4-flexfiles-v2}}
apply to its ordinary READ, WRITE, and COMMIT operations. Replica
selection does not authenticate a writer or establish the integrity
of a replica's bytes.

# IANA Considerations

This document supplies the encoding specification for values
1 (FFV2_ENCODING_PASSTHROUGH)
in the registry established by
{{I-D.haynes-nfsv4-flexfiles-v2-encoding-registry}}. The registry
document contains the initial assignment table.

--- back

# Acknowledgments
{:numbered="false"}

The contributors to the original flexible file v2 layout draft
made these specifications possible. The full acknowledgments
appear in {{I-D.haynes-nfsv4-flexfiles-v2-requirements}}.
