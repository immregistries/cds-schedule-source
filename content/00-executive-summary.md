# Executive Summary

::: {.status-notice}
**Version 0.2.0: working draft for community discussion.**

This is a working proposal, not guidance. Nothing in this document is a
published standard, an HL7 ballot, approved, adopted, or final. Working
decisions are current positions for discussion, and any of them may change.
Open questions are left visible on purpose, in
[Working Decisions](90-working-decisions.md#working-decisions).

Corrections, and especially notes on what is missing, are welcome as comments
on the published page, as GitHub issues, or in
[topic 25](https://informatics.immregistries.org/hub/es/topic/25).
:::

Immunization clinical decision support (CDS) engines forecast against a
published schedule, historically that of the Advisory Committee on Immunization
Practices (ACIP). Forecasts increasingly follow other schedule authorities, such
as professional societies or jurisdictions. Systems that receive a forecast
need to know which schedule it follows.

<!-- changed v0.2.0: PHIN VADS has been sunset, with no successor process yet. -->

Today there is only one code for this. An HL7 v2 query response can carry
the schedule used in LOINC 59779-9, *Immunization schedule used*, but the only
value defined is `VXC16`, ACIP. In FHIR, the ImmDS + HALO draft has a *Schedule
Authority* extension with no code binding. PHIN VADS, where `VXC16` was
published, has been sunset, and no location documents even `VXC16`.

An implementer has asked which codes to send for non-ACIP schedules, and who
will maintain them. They need a national answer, not one per state.

<!-- changed v0.2.0 feedback: The guide now proposes an approach. -->

This Topic Reference
[proposes an approach](04-proposed-approach.md#proposed-approach) that can
be used now:

- ACIP keeps `VXC16`. Other authorities, such as `AAP`, `AAFP`, `ACOG` and
  `IDSA`, get **human-readable codes** in the HL7 local code system **`99SAU`**,
  shared nationally. This follows current HL7 rules and needs no coordination of
  codes with CDC.
- When more than one authority applies, the 59779-9 observation is repeated,
  **one OBX per authority**. OBX-5 is not repeated.
- The schedule used is **informative metadata** for the people reading a
  forecast. Receiving systems should show it; it does not change how they
  process the results.
- It is sent in query responses only, not in VXU.

Still open: codes for FHIR, who maintains the list, codes for jurisdiction
schedules, and a permanent home. Until then, the recommendation is documented
here.
