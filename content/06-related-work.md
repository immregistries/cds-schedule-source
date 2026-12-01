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

## Implementations {#implementations}

<!-- changed v0.3.0: New section describing how ICE, an open-source CDS engine, reports schedule authorities. -->

Current implementations are described for comparison with the
[Proposed Approach](04-proposed-approach.md). They are not proposals.

### ICE {#ice}

The open-source Immunization Calculation Engine (ICE) documents its
[schedule authority codes](https://github.com/cdsframework/ice/blob/main-v2/docs/reference/schedule-authority.md)
and [how it outputs them](https://github.com/cdsframework/ice/blob/main-v2/docs/configuration/output-configuration.md#vaccine-group-rules-artifact-and-schedule-authorities):

- It returns the schedule authority or authorities configured for each vaccine
  group recommendation. It does not take an authority in the request. Output is
  off unless the service-wide setting `output-schedule-authorities` is enabled.
- In its SOAP/vMR interface, each authority is an `observationResult` under the
  forecast proposal, with focus code `ICE_VACCINE_GROUP_SCHEDULE_AUTHORITIES`
  and the authority code, in code system `2.16.840.1.113883.3.795.12.100.12`,
  as its interpretation.
- In FHIR, it uses base `ImmunizationRecommendation.recommendation.authority`,
  treated as repeating. Each authority is a reference to an Organization,
  identified by system `http://terminology.cdsframework.org/ice/schedule-authority`
  and the authority code. Several authorities share one recommendation, as in
  [WD-6](90-working-decisions.md#wd-6).
- Its documentation does not cover HL7 v2. A system that returns ICE results in
  a query response maps the codes to 59779-9 itself
  ([OQ-9](90-working-decisions.md#oq-9)).

| ICE code | Schedule authority | Proposed HL7 v2 code |
|---|---|---|
| `ACIP_CDC` | [SA-1](03-schedule-authorities.md#sa-1) ACIP (CDC) | `VXC16^ACIP^CDCPHINVS` |
| `AAP` | [SA-2](03-schedule-authorities.md#sa-2) AAP | `AAP^AAP^99SAU` |
| `AAFP` | [SA-3](03-schedule-authorities.md#sa-3) AAFP | `AAFP^AAFP^99SAU` |
