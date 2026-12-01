# Sources

Source material informs the canonical content but is not itself authoritative.
Where sources disagree, the disagreement is recorded as an open question in
[the working decisions appendix](../content/90-working-decisions.md) rather than
resolved silently.

Source documents are not copied into this repository. Content drawn from them
is rewritten, reviewed, and placed in `content/`. Nothing private is committed;
`sources/private/` is ignored by Git as a safeguard.

## Public sources

| Source | Date | Use |
|---|---|---|
| [InteropHub topic 25: CDS Schedule Source](https://informatics.immregistries.org/hub/es/topic/25) | Current | Community coordination, meetings, and discussion notes |
| CDC HL7 v2.5.1 Implementation Guide for Immunization Messaging, Release 1.5 | Published | 59779-9 in the query response and its value set (v0.1.0) |
| CDC Technical Assistance Bulletin: *CDS in RSP Alignment* | September 2026 | 59779-9 usage (MAY return) for evaluation and forecast (v0.1.0) |
| SISC Message Structure Guidance | Current | VXU and RSP OBX usage and LOINC tables (v0.1.0) |
| [ImmDS + HALO FHIR IG working draft](https://github.com/immregistries/immds-halo-fhir-ig-working-draft), v0.1.0 | Draft | *Schedule Authority* extension (v0.1.0) |
| [Immunization CDS Topic Reference](https://immregistries.github.io/immunization-cds/latest/) | Working draft | Definitions of Schedule Authority and Knowledge Base (v0.1.0) |

## Working documents

Documents held outside the repository are listed here by title, date, and use.
Each is reviewed before its content is used.

| Document | Date | Use |
|---|---|---|
| Draft technical guidance, *Enabling Risk-Based CDS through HL7 V2 Query and Response*, v0.3 | December 2026, in revision | The Proposed Approach: `99SAU` codes, one OBX per authority, display guidance (v0.2.0) |
| Comments on the v0.1.0 web guide, InteropHub | 1 December 2026 | PHIN VADS status, the TAB link, OBX-5, code system options, VXU, OQ-4 and OQ-7 (v0.2.0) |
| AIRA technical assistance records | May and November 2026 | Implementer questions and earlier discussion, summarized without identifying requesters (v0.1.0) |
| [Initial working draft](../review/2026-12-01-initial-draft.md) | 1 December 2026 | The text version 0.1.0 was split from |
