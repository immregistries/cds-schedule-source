# Current State

## HL7 v2 {#hl7-v2}

- In the CDC HL7 v2.5.1 Implementation Guide for Immunization Messaging
  (Release 1.5), the query response (Z32/Z42) carries the schedule used in an OBX
  with OBX-3 = `59779-9^Immunization schedule used^LN`.
- The only value in its value set is `VXC16^ACIP^CDCPHINVS`.
<!-- changed v0.2.0: Added the link to the bulletin. -->
- The September 2026 CDC Technical Assistance Bulletin (TAB),
  [*CDS in RSP Alignment*](https://repository.immregistries.org/files/resources/6644ed1c1e7bc/tab_cds_in_rsp_alignment.pdf),
  lists 59779-9 as **MAY return** for evaluation and for forecast. It defines no
  values beyond ACIP.
- Because the observation is optional, conformance testing (for example the
  Immunization Test Suite) accepts a response without it.
<!-- changed v0.2.0: 30982-3 is described by its use in evaluation and in forecast. -->
- The schedule belongs in 59779-9 ([WD-4](90-working-decisions.md#wd-4)).
  LOINC 30982-3 carries the reason for a dose's validity in the evaluation and
  the reason for a recommendation in the forecast; it does not name the
  schedule.
- For combination vaccines, the 59779-9 for each component vaccine group shares
  its OBX-4 sub-ID with that group's 30956-7, 59781-5 and 30973-2 OBXs.
<!-- changed v0.2.0: OBX-5 is constrained to one value in every profile; the claim about base HL7 v2 was removed. -->
- The IIS implementation guide constrains OBX-5 to a single value [1..1] in all
  profiles. More than one authority is therefore sent as more than one OBX
  ([WD-6](90-working-decisions.md#wd-6)).

## FHIR {#fhir}

- The ImmDS + HALO FHIR IG (draft, v0.1.0) defines a *Schedule Authority*
  extension on `ImmunizationEvaluation` and `ImmunizationRecommendation`. It has
  no code binding yet.
<!-- changed v0.2.0: Change requests already exist. -->
- Base FHIR `ImmunizationEvaluation.authority` and
  `ImmunizationRecommendation.authority` exist but do not repeat. Change
  requests to make them repeatable already exist and are to be identified
  ([OQ-7](90-working-decisions.md#oq-7)).
- The [Immunization CDS Topic Reference](https://immregistries.github.io/immunization-cds/latest/)
  (topic 1) defines *Schedule Authority* and *Knowledge Base*. This topic uses
  those definitions rather than restating them
  ([WD-2](90-working-decisions.md#wd-2)).

## Code set publication {#code-set-publication}

<!-- changed v0.2.0: PHIN VADS has been sunset, and no location documents even VXC16. -->
- `VXC16` was published in a CDC value set through PHIN VADS (code system
  `CDCPHINVS`).
- PHIN VADS has been sunset. The successor process for creating and
  distributing new codes is not clear, and no location has been provided to
  document even `VXC16`. See
  [Where the codes will live](05-code-system-and-publication.md#where-the-codes-will-live).
