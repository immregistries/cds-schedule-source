# Code System and Publication

## Options for the code system {#code-system-options}

Options for [OQ-1](90-working-decisions.md#oq-1). CS-E is the one proposed
([WD-7](90-working-decisions.md#wd-7)); the others are kept for comparison.

<!-- changed v0.3.0 rows=CS-C: ICE noted as an example. -->

<!-- row-anchors -->

| ID | Option | Considerations |
|---|---|---|
| CS-A | **Extend the CDC value set.** Add new codes alongside `VXC16`, following the VXC-style conventions or not. | Keeps continuity, but depends on CDC creating and publishing codes, and no process for that is in place. |
| CS-B | **A community-maintained code system.** AIRA or the IFG publishes and versions the list with a stable identifier, for use in HL7 v2 (a registered coding system name for OBX-5.3) and in FHIR (a canonical URI). | Independent of PHIN VADS, but needs governance and an HL7 v2 coding system registration. |
| CS-C | **Organization identifiers.** Identify the authority as an organization rather than through a coded concept. | Fits FHIR better than HL7 v2. ICE already identifies authorities this way in FHIR ([ICE](06-related-work.md#ice)). |
| CS-D | **Do nothing for now.** Send ACIP only and omit 59779-9 otherwise. | See [Interim guidance](04-proposed-approach.md#interim-guidance). |
| CS-E | **A national local code system.** Human-readable codes in `99SAU`, with `VXC16` kept for ACIP. | Proposed. Follows HL7 rules for local code systems and needs no coordination with CDC. Still a local code system, but local to the United States rather than to one state. See the [Proposed Approach](04-proposed-approach.md#proposed-codes). |

## Where the codes will live {#where-the-codes-will-live}

*To be decided* ([OQ-2](90-working-decisions.md#oq-2)). Considerations:

- The permanent home for IIS value sets after the PHIN VADS sunset, as planned
  with CDC and the next release of the HL7 v2 implementation guide
  (Release 2.0).
- This Topic Reference is the interim home for whatever is recommended
  ([WD-1](90-working-decisions.md#wd-1)).
- FHIR and HL7 v2 should share a single list
  ([WD-5](90-working-decisions.md#wd-5)).
