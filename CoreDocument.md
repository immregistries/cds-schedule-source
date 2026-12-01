<!--
GENERATED FILE. DO NOT EDIT DIRECTLY.

The authoritative source is in content/. Regenerate this reading copy with:
    python process/tools/build_core_markdown.py --assembly CDSScheduleSource.qmd
-->

# CDS Schedule Source

*Working Proposal for Community Discussion — Not a Standard or Final Decision*

> This is a generated reading copy for GitHub. For review and editing, use the
> [canonical section files](content/README.md).

---

# Executive Summary

> **Version 0.1.0: working draft for community discussion.**
>
> This is a collection point for information, not guidance. Nothing in this
> document is a published standard, an HL7 ballot, approved, adopted, or final.
> Working decisions are current positions for discussion, and any of them may
> change. Open questions are left visible on purpose, in
> [Working Decisions](content/90-working-decisions.md#working-decisions).
>
> Corrections, and especially notes on what is missing, are welcome as comments
> on the published page, as GitHub issues, or in
> [topic 25](https://informatics.immregistries.org/hub/es/topic/25).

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
  list of [candidates](content/03-schedule-authorities.md#schedule-authorities);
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

---

# Scope

This Topic Reference collects what is needed to identify, in immunization
messages, the schedule authority that a CDS evaluation or forecast follows.

## In scope

- The list of codes that identify schedule authorities.
- How to send them in HL7 v2 (LOINC 59779-9, *Immunization schedule used*) and
  in FHIR (the ImmDS + HALO *Schedule Authority* extension), including when more
  than one authority applies.
- Interim guidance for implementers who need to act before the codes are
  published.
- Who maintains the codes, and where they are published.

## Out of scope

- What a Schedule Authority and a Knowledge Base are. These are defined by
  [Immunization CDS (ImmDS + HALO), topic 1](https://immregistries.github.io/immunization-cds/latest/).
- The immunization schedules themselves, and any clinical policy (not covered
  by any current topic).
- Other improvements to the CDS content of the query response. See
  [CDS Response Improvements (RSP), topic 53](https://informatics.immregistries.org/hub/es/topic/53).
- General rules for LOINC observations in OBX segments. See
  [LOINC Usage in OBX, topic 65](https://informatics.immregistries.org/hub/es/topic/65).
- Describing other countries' advisory groups. See
  [National Immunization Technical Advisory Groups, topic 89](https://informatics.immregistries.org/hub/es/topic/89).

## Not yet decided

- Whether jurisdiction schedules get codes of their own, or are expressed
  through the Knowledge Base ([OQ-4](content/90-working-decisions.md#oq-4)).
- Whether the same codes are also used in VXU messages, or only in responses
  ([OQ-5](content/90-working-decisions.md#oq-5)).

---

# Background

## Questions from implementers {#implementer-questions}

The topic was opened from a technical assistance request in November 2026. An
IIS vendor implementing forecasting in Z32 and Z42 query responses, following
the September 2026 CDC Technical Assistance Bulletin, asked:

1. Are there recommended or planned codes for non-ACIP schedules?
2. Which code system goes in OBX-5.3? (Local codes should be avoided.)
3. With PHIN VADS sunset, who will maintain these codes?
4. In the interim, should a system send `VXC16` for ACIP only and omit 59779-9
   otherwise, or use documented local codes?

These questions frame the chapters that follow. They are not answered yet; see
the [open questions](content/90-working-decisions.md#open-questions).

## Earlier discussion {#earlier-discussion}

A technical assistance discussion in May 2026 about the schedule authority in
query responses proposed this approach:

- The schedule authority applies at the vaccine group level within a forecast,
  and possibly an evaluation. It is not set per dose and is not tied to the
  assessment date.
- The CDS engine decides which authorities apply, and there may be more than
  one. A response must not claim an authority whose guidance was not used.
- Extend the existing *Immunization schedule used* observation with a value set
  beyond ACIP, and support more than one value. EHR input is needed, because
  either way of repeating it may break existing EHR interfaces. Certified EHR
  technology (CEHRT) is expected to display this LOINC when it is returned.
- Draft a formal request for the Immunization Focus Group (IFG). Whether it went
  forward is [OQ-6](content/90-working-decisions.md#oq-6).

The first two points are now working decisions
[WD-3](content/90-working-decisions.md#wd-3) and [WD-4](content/90-working-decisions.md#wd-4).

---

# Current State

## HL7 v2 {#hl7-v2}

- In the CDC HL7 v2.5.1 Implementation Guide for Immunization Messaging
  (Release 1.5), the query response (Z32/Z42) carries the schedule used in an OBX
  with OBX-3 = `59779-9^Immunization schedule used^LN`.
- The only value in its value set is `VXC16^ACIP^CDCPHINVS`.
- The September 2026 CDC Technical Assistance Bulletin (TAB), *CDS in RSP
  Alignment*, lists 59779-9 as **MAY return** for evaluation and for forecast. It
  defines no values beyond ACIP.
- Because the observation is optional, conformance testing (for example the
  Immunization Test Suite) accepts a response without it.
- The schedule belongs in 59779-9 ([WD-4](content/90-working-decisions.md#wd-4)).
  LOINC 30982-3 is mainly used for the reason a dose is invalid, not to name the
  schedule.
- For combination vaccines, the 59779-9 for each component vaccine group shares
  its OBX-4 sub-ID with that group's 30956-7, 59781-5 and 30973-2 OBXs.
- The IIS implementation guide limits OBX-5 to a single value, but base HL7 v2
  allows OBX-5 to repeat. When more than one authority applies, there are two
  possible approaches: repeat OBX-5, or repeat the OBX segment
  ([OQ-3](content/90-working-decisions.md#oq-3)).

## FHIR {#fhir}

- The ImmDS + HALO FHIR IG (draft, v0.1.0) defines a *Schedule Authority*
  extension on `ImmunizationEvaluation` and `ImmunizationRecommendation`. It has
  no code binding yet.
- Base FHIR `ImmunizationEvaluation.authority` and
  `ImmunizationRecommendation.authority` exist but do not repeat. Change
  requests may be needed to make them repeatable
  ([OQ-7](content/90-working-decisions.md#oq-7)).
- The [Immunization CDS Topic Reference](https://immregistries.github.io/immunization-cds/latest/)
  (topic 1) defines *Schedule Authority* and *Knowledge Base*. This topic uses
  those definitions rather than restating them
  ([WD-2](content/90-working-decisions.md#wd-2)).

## Code set publication {#code-set-publication}

- `VXC16` lives in a CDC value set published through PHIN VADS (code system
  `CDCPHINVS`).
- PHIN VADS is being sunset. A long-term home for the IIS value sets published
  there has not been named. See
  [Where the codes will live](content/04-code-system-and-publication.md#where-the-codes-will-live).

---

# Schedule Authorities

These are candidates to collect and confirm. No codes are assigned, other than
the existing ACIP code. Suggestions for missing candidates are welcome.

| ID | Candidate | Notes |
|---|---|---|
| SA-1 | ACIP (CDC) | Existing code: `VXC16` (`CDCPHINVS`) |
| SA-2 | American Academy of Pediatrics (AAP) | Implementers report forecasts following AAP |
| SA-3 | American Academy of Family Physicians (AAFP) | To confirm |
| SA-4 | American College of Obstetricians and Gynecologists (ACOG) | To confirm |
| SA-5 | Jurisdiction (state, territorial or local) schedules | One code per jurisdiction, or a pattern? See [OQ-4](content/90-working-decisions.md#oq-4) |
| SA-6 | Other countries' national immunization technical advisory groups (NITAGs) | See [topic 89](https://informatics.immregistries.org/hub/es/topic/89) |

---

# Code System and Publication

## Options for the code system {#code-system-options}

Options to discuss for [OQ-1](content/90-working-decisions.md#oq-1). None has been
chosen.

| ID | Option | Considerations |
|---|---|---|
| CS-A | **Extend the CDC value set.** Add new VXC-style codes alongside `VXC16`. | Keeps continuity, but depends on CDC naming a successor to PHIN VADS. |
| CS-B | **A community-maintained code system.** AIRA or the IFG publishes and versions the list with a stable identifier, for use in HL7 v2 (a registered coding system name for OBX-5.3) and in FHIR (a canonical URI). | Independent of PHIN VADS, but needs governance and an HL7 v2 coding system registration. |
| CS-C | **Organization identifiers.** Identify the authority as an organization rather than through a coded concept. | Fits FHIR better than HL7 v2. |
| CS-D | **Do nothing for now.** Send ACIP only and omit 59779-9 otherwise. | See [Interim guidance](content/05-interim-guidance.md#interim-guidance). |

## Where the codes will live {#where-the-codes-will-live}

*To be decided* ([OQ-2](content/90-working-decisions.md#oq-2)). Considerations:

- The permanent home for IIS value sets after the PHIN VADS sunset, as planned
  with CDC and the next release of the HL7 v2 implementation guide
  (Release 2.0).
- This Topic Reference is the interim home for whatever is recommended
  ([WD-1](content/90-working-decisions.md#wd-1)).
- FHIR and HL7 v2 should share a single list
  ([WD-5](content/90-working-decisions.md#wd-5)).

---

# Interim Guidance

*To be decided* ([OQ-8](content/90-working-decisions.md#oq-8)). These options have been
raised for implementers who need to act before codes are published.

| ID | Option | Considerations |
|---|---|---|
| IG-1 | Send `VXC16^ACIP^CDCPHINVS` when the forecast follows ACIP, and omit 59779-9 when it does not. | 59779-9 is optional, so this stays conformant. A non-ACIP forecast is sent without its schedule. |
| IG-2 | Send documented local codes for non-ACIP schedules. | Informs trading partners, but may conflict with codes published later. |

---

# Related Work

Related topics are linked rather than repeated here.

## Related topics

| Topic | Relationship to this work |
|---|---|
| [Immunization CDS (ImmDS + HALO), topic 1](https://informatics.immregistries.org/hub/es/topic/1) | Defines Schedule Authority and Knowledge Base, and owns the FHIR *Schedule Authority* extension. Its [Topic Reference](https://immregistries.github.io/immunization-cds/latest/) is linked for those definitions. |
| [CDS Contextual Conditions, topic 7](https://informatics.immregistries.org/hub/es/topic/7) | Patient circumstances an engine may use. Related to how jurisdictional or other adaptations are expressed. |
| [CDS Shared Decision Support (SCDM), topic 20](https://informatics.immregistries.org/hub/es/topic/20) | Recommendation category. |
| [CDS Response Improvements (RSP), topic 53](https://informatics.immregistries.org/hub/es/topic/53) | Other improvements to CDS content in the query response. |
| [LOINC Usage in OBX, topic 65](https://informatics.immregistries.org/hub/es/topic/65) | General rules for LOINC observations, including 59779-9 and 30982-3. |
| [National Immunization Technical Advisory Groups, topic 89](https://informatics.immregistries.org/hub/es/topic/89) | Other countries' advisory groups, candidates for schedule authority codes. |

---

# Appendix: Working Decisions and Open Questions

This appendix consolidates the working decisions on the topic and the
questions still open. A working decision is the current position for
discussion, not a final or approved decision. Each records where it came from so
it can be revisited. IDs are kept stable.

## Working decisions

| ID | Working decision | Basis |
|---|---|---|
| WD-1 | Until a permanent home is found, whatever the community recommends for identifying schedule authorities in immunization messages is documented in this Topic Reference. | Topic direction, December 2026 |
| WD-2 | This topic uses the definitions of Schedule Authority and Knowledge Base in the Immunization CDS Topic Reference (topic 1) rather than restating them. | Topic 1 WD-11 |
| WD-3 | The schedule authority applies at the vaccine group level within a forecast, and possibly an evaluation, not per dose. The CDS engine decides which authorities apply; there may be more than one, and a response must not claim an authority whose guidance was not used. | Technical assistance discussion, May 2026 (proposed approach) |
| WD-4 | In HL7 v2 the schedule is sent in LOINC 59779-9, not 30982-3. | Technical assistance discussion, May 2026 |
| WD-5 | FHIR and HL7 v2 should share a single list of schedule authority codes. | Topic direction, December 2026 |

## Open questions

Each question needs discussion before the affected text is settled. Questions
that belong to a related topic are referred there rather than answered here.

| ID | Question | Sources in tension | Status |
|---|---|---|---|
| OQ-1 | Which code system and identifier goes in OBX-5.3, and in FHIR? | [Options CS-A to CS-D](content/04-code-system-and-publication.md#code-system-options) | Open |
| OQ-2 | Who maintains the list, and through what process are codes added? | PHIN VADS sunset; no successor named | Open |
| OQ-3 | When more than one authority applies, should OBX-5 repeat or should the OBX repeat? What do EHRs need? | IIS IG limits OBX-5 to one value; base HL7 v2 allows repeats | Open; EHR input needed |
| OQ-4 | Should jurisdiction-specific schedules get their own codes, or should jurisdictional adaptations be expressed through the Knowledge Base (topic 1)? | [SA-5](content/03-schedule-authorities.md#sa-5); topic 1 Knowledge Base | Open |
| OQ-5 | Should the same codes be used in VXU, or only in query responses? | Not yet discussed | Open |
| OQ-6 | Did the IFG request from May 2026 go forward, and where does it stand? | [Earlier discussion](content/01-background.md#earlier-discussion) | To confirm |
| OQ-7 | Should change requests be filed to make base FHIR `ImmunizationEvaluation.authority` and `ImmunizationRecommendation.authority` repeatable? | [FHIR](content/02-current-state.md#fhir) | Open |
| OQ-8 | What should implementers send before codes are published? | [Options IG-1 and IG-2](content/05-interim-guidance.md#interim-guidance) | Open |
