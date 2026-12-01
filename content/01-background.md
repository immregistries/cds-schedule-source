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
the [open questions](90-working-decisions.md#open-questions).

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
  forward is [OQ-6](90-working-decisions.md#oq-6).

The first two points are now working decisions
[WD-3](90-working-decisions.md#wd-3) and [WD-4](90-working-decisions.md#wd-4).
