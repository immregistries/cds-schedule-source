# Code System and Publication

## Options for the code system {#code-system-options}

Options to discuss for [OQ-1](90-working-decisions.md#oq-1). None has been
chosen.

<!-- row-anchors -->

| ID | Option | Considerations |
|---|---|---|
| CS-A | **Extend the CDC value set.** Add new VXC-style codes alongside `VXC16`. | Keeps continuity, but depends on CDC naming a successor to PHIN VADS. |
| CS-B | **A community-maintained code system.** AIRA or the IFG publishes and versions the list with a stable identifier, for use in HL7 v2 (a registered coding system name for OBX-5.3) and in FHIR (a canonical URI). | Independent of PHIN VADS, but needs governance and an HL7 v2 coding system registration. |
| CS-C | **Organization identifiers.** Identify the authority as an organization rather than through a coded concept. | Fits FHIR better than HL7 v2. |
| CS-D | **Do nothing for now.** Send ACIP only and omit 59779-9 otherwise. | See [Interim guidance](05-interim-guidance.md#interim-guidance). |

## Where the codes will live {#where-the-codes-will-live}

*To be decided* ([OQ-2](90-working-decisions.md#oq-2)). Considerations:

- The permanent home for IIS value sets after the PHIN VADS sunset, as planned
  with CDC and the next release of the HL7 v2 implementation guide
  (Release 2.0).
- This Topic Reference is the interim home for whatever is recommended
  ([WD-1](90-working-decisions.md#wd-1)).
- FHIR and HL7 v2 should share a single list
  ([WD-5](90-working-decisions.md#wd-5)).
