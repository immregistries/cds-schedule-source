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
  submitting it to an IIS ([WD-8](90-working-decisions.md#wd-8)) (not covered
  by any current topic).
- Describing other countries' advisory groups. See
  [National Immunization Technical Advisory Groups, topic 89](https://informatics.immregistries.org/hub/es/topic/89).

## Not yet decided

- Whether jurisdiction schedules get codes of their own, or are expressed
  through the Knowledge Base ([OQ-4](90-working-decisions.md#oq-4)).
