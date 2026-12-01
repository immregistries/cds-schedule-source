# Proposed Approach

<!-- changed v0.2.0 feedback: New chapter. Proposes a national approach: human-readable codes in the US local code system 99SAU, one OBX per schedule authority. -->

This chapter proposes how to identify schedule authorities in HL7 v2 now,
nationally, without waiting for a permanent home for the codes. It was first
proposed in draft technical guidance on risk-based CDS in query and response
messages, which will refer to this Topic Reference for it. It is a working
proposal for discussion ([WD-7](90-working-decisions.md#wd-7)).

## Codes {#proposed-codes}

- ACIP keeps its existing code, `VXC16^ACIP^CDCPHINVS`.
- Other schedule authorities use **human-readable codes**, the authority's
  common abbreviation, in the HL7 local code system **`99SAU`** (schedule
  authority). The codes proposed so far are in
  [Schedule Authorities](03-schedule-authorities.md#schedule-authorities).
- Senders SHOULD use these codes when they return 59779-9.

Why this approach:

- **It follows current HL7 rules.** HL7 Table 0396 reserves coding system
  names beginning with `99` for local use, so `99SAU` needs no registration.
- **It is national, not per state.** `99SAU` is local to the United States
  immunization community, not to one jurisdiction, so every IIS and EHR can use
  the same codes.
- **It needs no code coordination with CDC.** PHIN VADS is gone, and no
  location has been provided to document even `VXC16`
  ([Code set publication](02-current-state.md#code-set-publication)).
- **The codes explain themselves.** Without infrastructure to look codes up,
  a reader can understand `AAP` or `ACOG` as sent.
- **It is informative metadata.** The schedule used tells the people reading a
  forecast which guidance it follows. It does not change how a receiving system
  processes or interprets the evaluation or forecast
  ([WD-9](90-working-decisions.md#wd-9)).

## Sending more than one authority {#multiple-authorities}

When more than one schedule authority applies, the response SHALL repeat the
59779-9 OBX, **one OBX per schedule authority**
([WD-6](90-working-decisions.md#wd-6)). OBX-5 is not repeated: the IIS
implementation guide constrains OBX-5 to a single value in all profiles, and a
repeated OBX-5 has no clear meaning.

## Where it is sent {#where-sent}

- 59779-9 may be returned with the evaluated history and with the forecast. In
  the forecast it remains **MAY return**, as in the September 2026 CDC Technical
  Assistance Bulletin.
- Each 59779-9 OBX shares its OBX-4 sub-ID with the other OBXs of the vaccine
  group it describes.
- It is sent only in query responses ([WD-8](90-working-decisions.md#wd-8)).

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
the codes is found ([OQ-2](90-working-decisions.md#oq-2)). Other interim
options raised earlier:

<!-- row-anchors -->

| ID | Option | Considerations |
|---|---|---|
| IG-1 | Send `VXC16^ACIP^CDCPHINVS` when the forecast follows ACIP, and omit 59779-9 when it does not. | 59779-9 is optional, so this stays conformant. A non-ACIP forecast is sent without its schedule. |
| IG-2 | Send documented local codes for non-ACIP schedules. | Informs trading partners, but codes would differ from system to system. The proposed approach is a single national version of this option. |
