# Current State

## HL7 v2 {#hl7-v2}

- In the CDC HL7 v2.5.1 Implementation Guide for Immunization Messaging
  (Release 1.5), the query response (Z32/Z42) carries the schedule used in an OBX
  with OBX-3 = `59779-9^Immunization schedule used^LN`.
- The only value in its value set is `VXC16^ACIP^CDCPHINVS`.
- The September 2026 CDC Technical Assistance Bulletin (TAB),
  [*CDS in RSP Alignment*](https://repository.immregistries.org/files/resources/6644ed1c1e7bc/tab_cds_in_rsp_alignment.pdf),
  lists 59779-9 as **MAY return** for evaluation and for forecast. It defines no
  values beyond ACIP.
- Because the observation is optional, conformance testing (for example the
  Immunization Test Suite) accepts a response without it.
- The schedule belongs in 59779-9 ([WD-4](90-working-decisions.md#wd-4)).
  LOINC 30982-3 carries the reason for a dose's validity in the evaluation and
  the reason for a recommendation in the forecast; it does not name the
  schedule.
- For combination vaccines, the 59779-9 for each component vaccine group shares
  its OBX-4 sub-ID with that group's 30956-7, 59781-5 and 30973-2 OBXs.
- The IIS implementation guide constrains OBX-5 to a single value [1..1] in all
  profiles. More than one authority is therefore sent as more than one OBX
  ([WD-6](90-working-decisions.md#wd-6)).

## FHIR {#fhir}

- The ImmDS + HALO FHIR IG (draft, v0.1.0) defines a *Schedule Authority*
  extension on `ImmunizationEvaluation` and `ImmunizationRecommendation`. It has
  no code binding yet.
<!-- changed v0.3.0: The change requests are identified and linked. -->
- Base FHIR `ImmunizationEvaluation.authority` and
  `ImmunizationRecommendation.authority` exist but do not repeat. Change
  requests against the Immunization Incubator, all unresolved as of December
  2026 ([OQ-7](90-working-decisions.md#oq-7)):
  - [FHIR-56989](https://jira.hl7.org/browse/FHIR-56989): make
    `ImmunizationEvaluation.authority` 0..*.
  - [FHIR-56990](https://jira.hl7.org/browse/FHIR-56990): make
    `ImmunizationRecommendation.authority` 0..*.
  - [FHIR-57247](https://jira.hl7.org/browse/FHIR-57247): move
    `ImmunizationRecommendation.authority` into the `recommendation` backbone
    element, so each recommendation can name its own authority.
- [ICE](06-related-work.md#ice) already returns a repeating
  `ImmunizationRecommendation.recommendation.authority`. The
  [ImmDS + HALO call of October 1, 2026](https://informatics.immregistries.org/hub/es/agenda?meetingId=65)
  ([topic 1](https://informatics.immregistries.org/hub/es/topic/1)) discussed
  implementing these tickets in ICE ahead of the Immunization Incubator.

- The [Immunization CDS Topic Reference](https://immregistries.github.io/immunization-cds/latest/)
  (topic 1) defines *Schedule Authority* and *Knowledge Base*. This topic uses
  those definitions rather than restating them
  ([WD-2](90-working-decisions.md#wd-2)).

## Code set publication {#code-set-publication}

- `VXC16` was published in a CDC value set through PHIN VADS (code system
  `CDCPHINVS`).
- PHIN VADS has been sunset. The successor process for creating and
  distributing new codes is not clear, and no location has been provided to
  document even `VXC16`. See
  [Where the codes will live](05-code-system-and-publication.md#where-the-codes-will-live).
