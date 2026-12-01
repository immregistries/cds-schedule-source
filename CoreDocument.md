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

> **Version 0.2.0: working draft for community discussion.**
>
> This is a working proposal, not guidance. Nothing in this document is a
> published standard, an HL7 ballot, approved, adopted, or final. Working
> decisions are current positions for discussion, and any of them may change.
> Open questions are left visible on purpose, in
> [Working Decisions](content/90-working-decisions.md#working-decisions).
>
> Corrections, and especially notes on what is missing, are welcome as comments
> on the published page, as GitHub issues, or in
> [topic 25](https://informatics.immregistries.org/hub/es/topic/25).

Immunization clinical decision support (CDS) engines forecast against a
published schedule, historically that of the Advisory Committee on Immunization
Practices (ACIP). Forecasts increasingly follow other schedule authorities, such
as professional societies or jurisdictions. Systems that receive a forecast
need to know which schedule it follows.

> **Changed in v0.2.0:** PHIN VADS has been sunset, with no successor process yet.

Today there is only one code for this. An HL7 v2 query response can carry
the schedule used in LOINC 59779-9, *Immunization schedule used*, but the only
value defined is `VXC16`, ACIP. In FHIR, the ImmDS + HALO draft has a *Schedule
Authority* extension with no code binding. PHIN VADS, where `VXC16` was
published, has been sunset, and no location documents even `VXC16`.

An implementer has asked which codes to send for non-ACIP schedules, and who
will maintain them. They need a national answer, not one per state.

> **Changed in v0.2.0, feedback wanted:** The guide now proposes an approach.

This Topic Reference
[proposes an approach](content/04-proposed-approach.md#proposed-approach) that can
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

---

# What changed in v0.2.0

- [Executive Summary](#executive-summary): The guide now proposes an approach. *(feedback wanted)*
- [Schedule Authorities](#schedule-authorities): Proposed codes added from the Proposed Approach, and IDSA added as a candidate. *(feedback wanted)*
- [Proposed Approach](#proposed-approach): New chapter. Proposes a national approach: human-readable codes in the US local code system 99SAU, one OBX per schedule authority. *(feedback wanted)*
- [Working decisions](#working-decisions): New working decisions on sending several authorities, the proposed codes, VXU, and the role of the schedule used. *(feedback wanted)*
- [Executive Summary](#executive-summary): PHIN VADS has been sunset, with no successor process yet.
- [HL7 v2](#hl7-v2): Added the link to the bulletin.
- [HL7 v2](#hl7-v2): 30982-3 is described by its use in evaluation and in forecast.
- [HL7 v2](#hl7-v2): OBX-5 is constrained to one value in every profile; the claim about base HL7 v2 was removed.
- [FHIR](#fhir): Change requests already exist.
- [Code set publication](#code-set-publication): PHIN VADS has been sunset, and no location documents even VXC16.
- [Options for the code system](#options-for-the-code-system): CS-A now includes codes that do not follow VXC conventions; CS-E added as the proposed option.
- [Open questions](#open-questions): Statuses updated; OQ-3 and OQ-5 resolved, OQ-1 and OQ-8 have a proposed answer.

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
- Sending schedule authority in VXU messages: there is no use case for
  submitting it to an IIS ([WD-8](content/90-working-decisions.md#wd-8)) (not covered
  by any current topic).
- Describing other countries' advisory groups. See
  [National Immunization Technical Advisory Groups, topic 89](https://informatics.immregistries.org/hub/es/topic/89).

## Not yet decided

- Whether jurisdiction schedules get codes of their own, or are expressed
  through the Knowledge Base ([OQ-4](content/90-working-decisions.md#oq-4)).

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
> **Changed in v0.2.0:** Added the link to the bulletin.

- The September 2026 CDC Technical Assistance Bulletin (TAB),
  [*CDS in RSP Alignment*](https://repository.immregistries.org/files/resources/6644ed1c1e7bc/tab_cds_in_rsp_alignment.pdf),
  lists 59779-9 as **MAY return** for evaluation and for forecast. It defines no
  values beyond ACIP.
- Because the observation is optional, conformance testing (for example the
  Immunization Test Suite) accepts a response without it.
> **Changed in v0.2.0:** 30982-3 is described by its use in evaluation and in forecast.

- The schedule belongs in 59779-9 ([WD-4](content/90-working-decisions.md#wd-4)).
  LOINC 30982-3 carries the reason for a dose's validity in the evaluation and
  the reason for a recommendation in the forecast; it does not name the
  schedule.
- For combination vaccines, the 59779-9 for each component vaccine group shares
  its OBX-4 sub-ID with that group's 30956-7, 59781-5 and 30973-2 OBXs.
> **Changed in v0.2.0:** OBX-5 is constrained to one value in every profile; the claim about base HL7 v2 was removed.

- The IIS implementation guide constrains OBX-5 to a single value [1..1] in all
  profiles. More than one authority is therefore sent as more than one OBX
  ([WD-6](content/90-working-decisions.md#wd-6)).

## FHIR {#fhir}

- The ImmDS + HALO FHIR IG (draft, v0.1.0) defines a *Schedule Authority*
  extension on `ImmunizationEvaluation` and `ImmunizationRecommendation`. It has
  no code binding yet.
> **Changed in v0.2.0:** Change requests already exist.

- Base FHIR `ImmunizationEvaluation.authority` and
  `ImmunizationRecommendation.authority` exist but do not repeat. Change
  requests to make them repeatable already exist and are to be identified
  ([OQ-7](content/90-working-decisions.md#oq-7)).
- The [Immunization CDS Topic Reference](https://immregistries.github.io/immunization-cds/latest/)
  (topic 1) defines *Schedule Authority* and *Knowledge Base*. This topic uses
  those definitions rather than restating them
  ([WD-2](content/90-working-decisions.md#wd-2)).

## Code set publication {#code-set-publication}

> **Changed in v0.2.0:** PHIN VADS has been sunset, and no location documents even VXC16.

- `VXC16` was published in a CDC value set through PHIN VADS (code system
  `CDCPHINVS`).
- PHIN VADS has been sunset. The successor process for creating and
  distributing new codes is not clear, and no location has been provided to
  document even `VXC16`. See
  [Where the codes will live](content/05-code-system-and-publication.md#where-the-codes-will-live).

---

# Schedule Authorities

> **Changed in v0.2.0, feedback wanted:** Proposed codes added from the Proposed Approach, and IDSA added as a candidate.

These are candidates to collect and confirm. Codes other than ACIP's are
proposed, not assigned; see the [Proposed Approach](content/04-proposed-approach.md#proposed-codes).
Suggestions for missing candidates are welcome.

| ID | Candidate | Proposed code | Notes |
|---|---|---|---|
| SA-1 | ACIP (CDC) | `VXC16^ACIP^CDCPHINVS` | Existing code |
| SA-2 | American Academy of Pediatrics (AAP) | `AAP^AAP^99SAU` | Implementers report forecasts following AAP |
| SA-3 | American Academy of Family Physicians (AAFP) | `AAFP^AAFP^99SAU` | |
| SA-4 | American College of Obstetricians and Gynecologists (ACOG) | `ACOG^ACOG^99SAU` | |
| SA-7 | Infectious Diseases Society of America (IDSA) | `IDSA^IDSA^99SAU` | |
| SA-5 | Jurisdiction (state, territorial or local) schedules | None proposed | One code per jurisdiction, or a pattern? See [OQ-4](content/90-working-decisions.md#oq-4) |
| SA-6 | Other countries' national immunization technical advisory groups (NITAGs) | None proposed | See [topic 89](https://informatics.immregistries.org/hub/es/topic/89) |

---

# Proposed Approach

> **Changed in v0.2.0, feedback wanted:** New chapter. Proposes a national approach: human-readable codes in the US local code system 99SAU, one OBX per schedule authority.

This chapter proposes how to identify schedule authorities in HL7 v2 now,
nationally, without waiting for a permanent home for the codes. It was first
proposed in draft technical guidance on risk-based CDS in query and response
messages, which will refer to this Topic Reference for it. It is a working
proposal for discussion ([WD-7](content/90-working-decisions.md#wd-7)).

## Codes {#proposed-codes}

- ACIP keeps its existing code, `VXC16^ACIP^CDCPHINVS`.
- Other schedule authorities use **human-readable codes**, the authority's
  common abbreviation, in the HL7 local code system **`99SAU`** (schedule
  authority). The codes proposed so far are in
  [Schedule Authorities](content/03-schedule-authorities.md#schedule-authorities).
- Senders SHOULD use these codes when they return 59779-9.

Why this approach:

- **It follows current HL7 rules.** HL7 Table 0396 reserves coding system
  names beginning with `99` for local use, so `99SAU` needs no registration.
- **It is national, not per state.** `99SAU` is local to the United States
  immunization community, not to one jurisdiction, so every IIS and EHR can use
  the same codes.
- **It needs no code coordination with CDC.** PHIN VADS is gone, and no
  location has been provided to document even `VXC16`
  ([Code set publication](content/02-current-state.md#code-set-publication)).
- **The codes explain themselves.** Without infrastructure to look codes up,
  a reader can understand `AAP` or `ACOG` as sent.
- **It is informative metadata.** The schedule used tells the people reading a
  forecast which guidance it follows. It does not change how a receiving system
  processes or interprets the evaluation or forecast
  ([WD-9](content/90-working-decisions.md#wd-9)).

## Sending more than one authority {#multiple-authorities}

When more than one schedule authority applies, the response SHALL repeat the
59779-9 OBX, **one OBX per schedule authority**
([WD-6](content/90-working-decisions.md#wd-6)). OBX-5 is not repeated: the IIS
implementation guide constrains OBX-5 to a single value in all profiles, and a
repeated OBX-5 has no clear meaning.

## Where it is sent {#where-sent}

- 59779-9 may be returned with the evaluated history and with the forecast. In
  the forecast it remains **MAY return**, as in the September 2026 CDC Technical
  Assistance Bulletin.
- Each 59779-9 OBX shares its OBX-4 sub-ID with the other OBXs of the vaccine
  group it describes.
- It is sent only in query responses ([WD-8](content/90-working-decisions.md#wd-8)).

## Display {#display}

Receiving systems SHOULD make the schedule used available to users. They
SHOULD keep it distinct from the status in the immunization series, the reason
for recommendation, and the recommendation category, so clinicians can tell
the patient's status, why a forecast was made, what kind of recommendation
applies, and which schedule authority it follows.

## Example {#example}

An illustrative forecast for one vaccine group that follows two schedule
authorities. Other segments of the response are left out.

```text
ORC|RE||9999^IIS
RXA|0|1|20261201||998^No Vaccination Administered^CVX|999||||||||||||||NA
OBX|1|CE|30956-7^Vaccine type^LN|1|88^Influenza, unspecified formulation^CVX||||||F
OBX|2|CE|59783-1^Status in immunization series^LN|1|LA13422-3^On schedule^LN||||||F
OBX|3|CE|59779-9^Immunization schedule used^LN|1|VXC16^ACIP^CDCPHINVS||||||F
OBX|4|CE|59779-9^Immunization schedule used^LN|1|AAP^AAP^99SAU||||||F
OBX|5|DT|30980-7^Date vaccine due^LN|1|20261201||||||F
```

## Interim guidance {#interim-guidance}

The proposed approach is meant to be usable now, before a permanent home for
the codes is found ([OQ-2](content/90-working-decisions.md#oq-2)). Other interim
options raised earlier:

| ID | Option | Considerations |
|---|---|---|
| IG-1 | Send `VXC16^ACIP^CDCPHINVS` when the forecast follows ACIP, and omit 59779-9 when it does not. | 59779-9 is optional, so this stays conformant. A non-ACIP forecast is sent without its schedule. |
| IG-2 | Send documented local codes for non-ACIP schedules. | Informs trading partners, but codes would differ from system to system. The proposed approach is a single national version of this option. |

---

# Code System and Publication

## Options for the code system {#code-system-options}

Options for [OQ-1](content/90-working-decisions.md#oq-1). CS-E is the one proposed
([WD-7](content/90-working-decisions.md#wd-7)); the others are kept for comparison.

> **Changed in v0.2.0 (CS-A, CS-E):** CS-A now includes codes that do not follow VXC conventions; CS-E added as the proposed option.

| ID | Option | Considerations |
|---|---|---|
| CS-A | **Extend the CDC value set.** Add new codes alongside `VXC16`, following the VXC-style conventions or not. | Keeps continuity, but depends on CDC creating and publishing codes, and no process for that is in place. |
| CS-B | **A community-maintained code system.** AIRA or the IFG publishes and versions the list with a stable identifier, for use in HL7 v2 (a registered coding system name for OBX-5.3) and in FHIR (a canonical URI). | Independent of PHIN VADS, but needs governance and an HL7 v2 coding system registration. |
| CS-C | **Organization identifiers.** Identify the authority as an organization rather than through a coded concept. | Fits FHIR better than HL7 v2. |
| CS-D | **Do nothing for now.** Send ACIP only and omit 59779-9 otherwise. | See [Interim guidance](content/04-proposed-approach.md#interim-guidance). |
| CS-E | **A national local code system.** Human-readable codes in `99SAU`, with `VXC16` kept for ACIP. | Proposed. Follows HL7 rules for local code systems and needs no coordination with CDC. Still a local code system, but local to the United States rather than to one state. See the [Proposed Approach](content/04-proposed-approach.md#proposed-codes). |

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

> **Changed in v0.2.0 (WD-6, WD-7, WD-8, WD-9), feedback wanted:** New working decisions on sending several authorities, the proposed codes, VXU, and the role of the schedule used.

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

> **Changed in v0.2.0 (OQ-1, OQ-3, OQ-4, OQ-5, OQ-7, OQ-8):** Statuses updated; OQ-3 and OQ-5 resolved, OQ-1 and OQ-8 have a proposed answer.

| ID | Question | Sources in tension | Status |
|---|---|---|---|
| OQ-1 | Which code system and identifier goes in OBX-5.3, and in FHIR? | [Options CS-A to CS-E](content/05-code-system-and-publication.md#code-system-options) | Proposed answer for HL7 v2 in WD-7; FHIR open |
| OQ-2 | Who maintains the list, and through what process are codes added? | PHIN VADS sunset; no successor named | Open |
| OQ-3 | When more than one authority applies, should OBX-5 repeat or should the OBX repeat? What do EHRs need? | IIS IG constrains OBX-5 to one value | Resolved by WD-6 |
| OQ-4 | Should jurisdiction-specific schedules get their own codes, or should jurisdictional adaptations be expressed through the Knowledge Base (topic 1)? | [SA-5](content/03-schedule-authorities.md#sa-5); topic 1 Knowledge Base | Open; low priority until someone asks to express this |
| OQ-5 | Should the same codes be used in VXU, or only in query responses? | Not yet discussed | Resolved by WD-8 |
| OQ-6 | Did the IFG request from May 2026 go forward, and where does it stand? | [Earlier discussion](content/01-background.md#earlier-discussion) | To confirm |
| OQ-7 | Should change requests be filed to make base FHIR `ImmunizationEvaluation.authority` and `ImmunizationRecommendation.authority` repeatable? | [FHIR](content/02-current-state.md#fhir) | Change requests already exist; to be identified and linked |
| OQ-8 | What should implementers send before codes are published? | [Interim guidance](content/04-proposed-approach.md#interim-guidance) | Proposed answer in WD-7 |
