# Appendix: Working Decisions and Open Questions

This appendix consolidates the working decisions on the topic and the
questions still open. A working decision is the current position for
discussion, not a final or approved decision. Each records where it came from so
it can be revisited. IDs are kept stable.

## Working decisions

<!-- row-anchors -->

| ID | Working decision | Basis |
|---|---|---|
| WD-1 | Until a permanent home is found, whatever the community recommends for identifying schedule authorities in immunization messages is documented in this Topic Reference. | Topic direction, December 2026 |
| WD-2 | This topic uses the definitions of Schedule Authority and Knowledge Base in the Immunization CDS Topic Reference (topic 1) rather than restating them. | Topic 1 WD-11 |
| WD-3 | The schedule authority applies at the vaccine group level within a forecast, and possibly an evaluation, not per dose. The CDS engine decides which authorities apply; there may be more than one, and a response must not claim an authority whose guidance was not used. | Technical assistance discussion, May 2026 |
| WD-4 | In HL7 v2 the schedule is sent in LOINC 59779-9, not 30982-3. | Technical assistance discussion, May 2026 |
| WD-5 | FHIR and HL7 v2 should share a single list of schedule authority codes. | Topic direction, December 2026 |
| WD-6 | When more than one schedule authority applies, the 59779-9 OBX is repeated, one per authority. OBX-5 is not repeated. Resolves OQ-3; feedback, especially from EHRs, is welcome. | IIS implementation guide constrains OBX-5 to [1..1]; draft risk-based CDS technical guidance, v0.3; topic direction, December 2026 |
| WD-7 | Proposed: schedule authorities other than ACIP are identified nationally with human-readable codes in the HL7 local code system `99SAU`; ACIP keeps `VXC16`. Proposed answer to OQ-1 and OQ-8. | Draft risk-based CDS technical guidance, v0.3; topic direction, December 2026 |
| WD-8 | Schedule authority is sent only in query responses, not in VXU. There is no use case for submitting it to an IIS. Resolves OQ-5. | Topic direction, December 2026 |
| WD-9 | The schedule used is informative metadata for the people reading a forecast. It does not change how a receiving system processes or interprets the evaluation or forecast. | Topic direction, December 2026 |

## Open questions

Each question needs discussion before the affected text is settled. Questions
that belong to a related topic are referred there rather than answered here.

<!-- row-anchors -->

<!-- changed v0.3.0 rows=OQ-1,OQ-7,OQ-9: ICE added as a source; change requests identified; new question on aligning ICE and national codes. -->

| ID | Question | Sources in tension | Status |
|---|---|---|---|
| OQ-1 | Which code system and identifier goes in OBX-5.3, and in FHIR? | [Options CS-A to CS-E](05-code-system-and-publication.md#code-system-options); [ICE](06-related-work.md#ice) uses Organization identifiers in FHIR | Proposed answer for HL7 v2 in WD-7; FHIR open |
| OQ-2 | Who maintains the list, and through what process are codes added? | PHIN VADS sunset; no successor named | Open |
| OQ-3 | When more than one authority applies, should OBX-5 repeat or should the OBX repeat? What do EHRs need? | IIS IG constrains OBX-5 to one value | Resolved by WD-6 |
| OQ-4 | Should jurisdiction-specific schedules get their own codes, or should jurisdictional adaptations be expressed through the Knowledge Base (topic 1)? | [SA-5](03-schedule-authorities.md#sa-5); topic 1 Knowledge Base | Open; low priority until someone asks to express this |
| OQ-5 | Should the same codes be used in VXU, or only in query responses? | Not yet discussed | Resolved by WD-8 |
| OQ-6 | Did the IFG request from May 2026 go forward, and where does it stand? | [Earlier discussion](01-background.md#earlier-discussion) | To confirm |
| OQ-7 | Should change requests be filed to make base FHIR `ImmunizationEvaluation.authority` and `ImmunizationRecommendation.authority` repeatable? | [FHIR](02-current-state.md#fhir) | Filed: FHIR-56989, FHIR-56990 and FHIR-57247; awaiting resolution |
| OQ-8 | What should implementers send before codes are published? | [Interim guidance](04-proposed-approach.md#interim-guidance) | Proposed answer in WD-7 |
| OQ-9 | Should implementation codes such as ICE's (`ACIP_CDC`, `AAP`, `AAFP`) align with the national codes, or should systems map between them? | [ICE](06-related-work.md#ice); [Proposed codes](04-proposed-approach.md#proposed-codes); WD-5 | Open |
