---
title: PASSTHROUGH Encoding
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
  I-D.haynes-nfsv4-flexfiles-v2-encoding-registry:
    title: Encoding Framework and Registry
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-encoding-registry-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-encoding-registry-00
    display: ENCODINGS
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
submissiontype: IETF

--- abstract

This document specifies the PASSTHROUGH encoding on byte blocks.

--- note_Note_to_Readers

This is an individual submission and does not reflect Working Group
consensus. Source and discussion information appear above.

--- middle

# Introduction

An encoding maps input bytes to an ordered collection of output shards.
Consuming protocols define parameter
carriage, framing, placement, access control, and repair operations.

In this document, k and m denote data and redundancy shard counts;
replication uses N for the copy count. The design motivation is
recorded in {{I-D.haynes-nfsv4-flexfiles-v2-requirements}}.

The encoding framework and registry are defined in
{{I-D.haynes-nfsv4-flexfiles-v2-encoding-registry}}.

# Requirements Language

{::boilerplate bcp14-tagged}

# PASSTHROUGH Encoding {#sec-encoding-passthrough}

PASSTHROUGH is the byte-identity transformation. Given an input block
D, the encoded output is D with the same length and byte order.
Decoding returns those bytes unchanged. No parity, padding, header,
checksum, or other bytes are added by this transformation.

The transformation has one input and one output. A consuming protocol
can apply it separately to multiple copies; copy count, placement,
and access behavior belong to that protocol's binding. The identity
transformation alone adds no redundancy or corruption detection.

An empty input produces an empty output. A decoder requires the full
encoded sequence to recover the full input.

# Security Considerations

Redundancy does not authenticate an encoder or establish the integrity
of reconstructed content. These transformations supply no access
control, transport protection, or version-selection mechanism.
Consuming protocols provide those mechanisms where required.

Implementations MUST validate parameter bounds, shard indices, lengths,
and arithmetic before allocating buffers or processing encoded input.
Resource limits MUST account for the encoded output and reconstruction
working space. Invalid input MUST NOT cause unchecked allocation or
out-of-bounds access.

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
