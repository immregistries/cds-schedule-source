# Executive Summary

::: {.status-notice}
**Version 0.1.0: working draft for community discussion.**

This is a collection point for information, not guidance. Nothing in this
document is a published standard, an HL7 ballot, approved, adopted, or final.
Working decisions are current positions for discussion, and any of them may
change. Open questions are left visible on purpose, in
[Working Decisions](90-working-decisions.md#working-decisions).

Corrections, and especially notes on what is missing, are welcome as comments
on the published page, as GitHub issues, or in
[topic 25](https://informatics.immregistries.org/hub/es/topic/25).
:::

Immunization clinical decision support (CDS) engines evaluate vaccination
histories and forecast future doses against a published immunization schedule.
In the United States that has historically meant the schedule of the Advisory
Committee on Immunization Practices (ACIP). Forecasts increasingly follow other
schedule authorities, such as professional societies, jurisdictions, or another
country's national immunization technical advisory group. Systems that receive a
forecast need to know which schedule it follows.

Today there is only one code for this. In HL7 v2 the response to an
immunization query can carry the schedule used in an observation with LOINC
59779-9, *Immunization schedule used*, but the only value defined is
`VXC16`, ACIP, in a CDC value set published through PHIN VADS. The observation
is optional. In FHIR, the ImmDS + HALO draft defines a *Schedule Authority*
extension with no code binding yet. PHIN VADS is being sunset, and no long-term
home for these codes has been named.

An implementer forecasting in query responses has asked whether codes for
non-ACIP schedules are planned, which code system to use, who will maintain the
codes, and what to send in the meantime. This Topic Reference gathers what is
known so the community can answer those questions. It covers:

- the **list of codes** that identify schedule authorities, starting from a
  list of [candidates](03-schedule-authorities.md#schedule-authorities);
- **how to send them** in HL7 v2 and in FHIR, including what to do when more
  than one authority applies;
- **options for the code system** and for who maintains and publishes it; and
- **interim guidance** for implementers who need to act before codes are
  published.

None of these is settled. The main open questions are which code system goes
in the message, who maintains the list and how codes are added, whether
several authorities are sent by repeating the value or the observation, and
whether jurisdiction schedules get codes of their own. Until a permanent home
is found, whatever the community recommends will be documented here.
