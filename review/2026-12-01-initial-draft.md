# CDS Schedule Source — Working Draft

> **Status:** Working draft, started 2026-12-01. This is a collection point for
> information, not guidance. Nothing here is approved, adopted, or final. It will
> be converted into a Topic Reference for InteropHub topic 25,
> [CDS Schedule Source](https://informatics.immregistries.org/hub/es/topic/25),
> and published from the `immregistries` GitHub organization.
>
> **Interim home:** Until a permanent home is found (see
> [Where the codes will live](#where-the-codes-will-live)), whatever the community
> recommends for identifying schedule authorities in immunization messages will be
> documented here.

## Purpose

Immunization clinical decision support (CDS) engines evaluate vaccination histories
and forecast future doses against a published immunization schedule. In the United
States that has historically meant the Advisory Committee on Immunization Practices
(ACIP) schedule. Forecasts increasingly follow other schedule authorities,
such as professional societies, jurisdictions, or another country's national
immunization technical advisory group. Systems that receive a forecast need to know
which schedule it follows.

This topic covers:

1. The **list of codes** that identify schedule authorities.
2. **How to send them** in HL7 v2 (LOINC 59779-9, *Immunization schedule used*) and
   in FHIR (the ImmDS + HALO *Schedule Authority* extension).
3. **Interim guidance** for implementers who need to act before the codes are
   published.
4. **Who maintains the codes**, and where they are published.

## Current state

### HL7 v2

- In the CDC HL7 v2.5.1 Implementation Guide for Immunization Messaging (Release
  1.5), the RSP (Z32/Z42) carries the schedule used in an OBX with
  OBX-3 = `59779-9^Immunization schedule used^LN`.
- The only value in the value set is `VXC16^ACIP^CDCPHINVS`.
- The September 2026 CDC Technical Assistance Bulletin (TAB), *CDS in RSP
  Alignment*, lists 59779-9 as **MAY return** for evaluation and for forecast. It
  defines no values beyond ACIP.
- Because the observation is optional, conformance testing (for example the
  Immunization Test Suite) accepts a response without it.
- The IIS IG limits OBX-5 to a single value, but base HL7 v2 allows OBX-5 to repeat.
  When more than one authority applies, there are two possible approaches: repeat
  OBX-5, or repeat the OBX segment.

### FHIR

- The ImmDS + HALO FHIR IG (draft, v0.1.0) defines a *Schedule Authority* extension
  on `ImmunizationEvaluation` and `ImmunizationRecommendation`. It has no code
  binding yet.
- Base FHIR `ImmunizationEvaluation.authority` and
  `ImmunizationRecommendation.authority` exist but do not repeat. Tickets may be
  needed to make them repeatable.
- The Immunization CDS Topic Reference (topic 1) defines *Schedule Authority* and
  *Knowledge Base*. This topic should use those definitions rather than restate them:
  <https://immregistries.github.io/immunization-cds/latest/>.

### Code set publication

- `VXC16` lives in a CDC value set published through PHIN VADS (code system
  `CDCPHINVS`).
- PHIN VADS is being sunset. A long-term home for IIS value sets published there
  has not been named. See [Where the codes will live](#where-the-codes-will-live).

## Questions from implementers

The following was asked by an IIS vendor implementing forecasting in Z32/Z42
responses per the September 2026 TAB (technical assistance, November 2026):

1. Are there recommended or planned codes for non-ACIP schedules?
2. Which code system goes in OBX-5.3? (Local codes should be avoided.)
3. With PHIN VADS sunset, who will maintain these codes?
4. In the interim, should a system send `VXC16` for ACIP only and omit 59779-9
   otherwise, or use documented local codes?

These questions frame the sections below. Answers are not settled yet.

## Earlier discussion

- **Schedule authority in RSP (technical assistance, May 2026).** Proposed approach:
  - The schedule authority applies at the vaccine group level within a forecast (and
    possibly an evaluation). It is not set per dose and is not tied to the
    assessment date.
  - The CDS engine decides which authorities apply, and there may be more than one.
    A response must not claim an authority whose guidance was not used.
  - Extend the existing *Schedule used* OBX with a value set beyond ACIP, and support
    more than one value. EHR input is needed, because either repetition approach may
    break existing EHR interfaces. Certified EHR technology (CEHRT) is expected to
    display this LOINC when it is returned.
  - A formal request was to be drafted for the Immunization Focus Group (IFG).
    *Status to confirm.*
- **30982-3 vs 59779-9.** The schedule belongs in 59779-9. LOINC 30982-3 is mainly
  used for the reason a dose is invalid, not to name the schedule.
- **Combination vaccines.** The 59779-9 for each component vaccine group shares
  its OBX-4 sub-ID with that group's 30956-7, 59781-5 and 30973-2 OBXs.

## Candidate schedule authorities

These are candidates to collect and confirm. No codes are assigned.

| Candidate | Notes |
|---|---|
| ACIP (CDC) | Existing code: `VXC16` (`CDCPHINVS`) |
| American Academy of Pediatrics (AAP) | Implementers report forecasts following AAP |
| American Academy of Family Physicians (AAFP) | To confirm |
| American College of Obstetricians and Gynecologists (ACOG) | To confirm |
| Jurisdiction (state, territorial or local) schedules | One code per jurisdiction, or a pattern? |
| Other countries' national immunization technical advisory groups (NITAGs) | See topic 89 |

## Options for the code system

Options to discuss. None has been chosen.

- **A. Extend the CDC value set.** Add new VXC-style codes alongside `VXC16`. This
  keeps continuity but depends on CDC naming a successor to PHIN VADS.
- **B. A community-maintained code system.** AIRA or the IFG publishes and versions
  the list with a stable identifier, for use in HL7 v2 (a registered coding system
  name for OBX-5.3) and in FHIR (a canonical URI). This is independent of PHIN VADS,
  but it needs governance and an HL7 v2 coding system registration.
- **C. Organization identifiers.** Identify the authority as an organization rather
  than through a coded concept. This fits FHIR better than v2.
- **D. Do nothing for now.** Send ACIP only and omit 59779-9 otherwise. See
  [Interim guidance](#interim-guidance).

## Interim guidance

*To be decided.* Options raised:

- Send `VXC16^ACIP^CDCPHINVS` when the forecast follows ACIP, and omit 59779-9 when
  it does not. 59779-9 is optional, so this stays conformant.
- Send documented local codes for non-ACIP schedules. This informs trading partners
  but may conflict with codes published later.

## Where the codes will live

*To be decided.* Considerations:

- The permanent home for IIS value sets after the PHIN VADS sunset, as planned with
  CDC and the next release of the HL7 v2 IG (Release 2.0).
- This Topic Reference is the interim home for whatever is recommended.
- FHIR and HL7 v2 should share a single list.

## Open questions

- OQ-1. Which code system and identifier goes in OBX-5.3?
- OQ-2. Who maintains the list, and through what process are codes added?
- OQ-3. When more than one authority applies, should OBX-5 repeat or should the OBX
  repeat? What do EHRs need?
- OQ-4. Should jurisdiction-specific schedules get their own codes, or should
  jurisdictional adaptations be expressed through the Knowledge Base (topic 1)?
- OQ-5. Should the same codes be used in VXU, or only in RSP?
- OQ-6. Did the IFG request from May 2026 go forward, and where does it stand?

## Related topics

- [Immunization CDS (ImmDS + HALO), topic 1](https://informatics.immregistries.org/hub/es/topic/1):
  defines Schedule Authority and Knowledge Base.
- [CDS Contextual Conditions, topic 7](https://informatics.immregistries.org/hub/es/topic/7)
- [CDS Shared Decision Support (SCDM), topic 20](https://informatics.immregistries.org/hub/es/topic/20):
  recommendation category.
- [CDS Response Improvements (RSP), topic 53](https://informatics.immregistries.org/hub/es/topic/53)
- [LOINC Usage in OBX, topic 65](https://informatics.immregistries.org/hub/es/topic/65)
- [National Immunization Technical Advisory Groups, topic 89](https://informatics.immregistries.org/hub/es/topic/89)

## Sources

- CDC HL7 v2.5.1 Implementation Guide for Immunization Messaging, Release 1.5
- CDC Technical Assistance Bulletin: *CDS in RSP Alignment* (September 2026)
- SISC Message Structure Guidance (VXU and RSP OBX usage, LOINC tables)
- ImmDS + HALO FHIR IG, draft v0.1.0: *Schedule Authority* extension
- AIRA technical assistance records (2026), summarized above without identifying
  requesters

## Next steps

1. Circulate this draft for feedback on what is missing.
2. Convert it into a Topic Reference (repository `immregistries/cds-schedule-source`,
   following the layout of `immregistries/immunization-cds`) and publish it.
3. Work the open questions and record decisions here.
