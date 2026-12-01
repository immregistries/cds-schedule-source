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
- The schedule belongs in 59779-9 ([WD-4](90-working-decisions.md#wd-4)).
  LOINC 30982-3 is mainly used for the reason a dose is invalid, not to name the
  schedule.
- For combination vaccines, the 59779-9 for each component vaccine group shares
  its OBX-4 sub-ID with that group's 30956-7, 59781-5 and 30973-2 OBXs.
- The IIS implementation guide limits OBX-5 to a single value, but base HL7 v2
  allows OBX-5 to repeat. When more than one authority applies, there are two
  possible approaches: repeat OBX-5, or repeat the OBX segment
  ([OQ-3](90-working-decisions.md#oq-3)).

## FHIR {#fhir}

- The ImmDS + HALO FHIR IG (draft, v0.1.0) defines a *Schedule Authority*
  extension on `ImmunizationEvaluation` and `ImmunizationRecommendation`. It has
  no code binding yet.
- Base FHIR `ImmunizationEvaluation.authority` and
  `ImmunizationRecommendation.authority` exist but do not repeat. Change
  requests may be needed to make them repeatable
  ([OQ-7](90-working-decisions.md#oq-7)).
- The [Immunization CDS Topic Reference](https://immregistries.github.io/immunization-cds/latest/)
  (topic 1) defines *Schedule Authority* and *Knowledge Base*. This topic uses
  those definitions rather than restating them
  ([WD-2](90-working-decisions.md#wd-2)).

## Code set publication {#code-set-publication}

- `VXC16` lives in a CDC value set published through PHIN VADS (code system
  `CDCPHINVS`).
- PHIN VADS is being sunset. A long-term home for the IIS value sets published
  there has not been named. See
  [Where the codes will live](04-code-system-and-publication.md#where-the-codes-will-live).
