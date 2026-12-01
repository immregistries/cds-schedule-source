# Interim Guidance

*To be decided* ([OQ-8](90-working-decisions.md#oq-8)). These options have been
raised for implementers who need to act before codes are published.

<!-- row-anchors -->

| ID | Option | Considerations |
|---|---|---|
| IG-1 | Send `VXC16^ACIP^CDCPHINVS` when the forecast follows ACIP, and omit 59779-9 when it does not. | 59779-9 is optional, so this stays conformant. A non-ACIP forecast is sent without its schedule. |
| IG-2 | Send documented local codes for non-ACIP schedules. | Informs trading partners, but may conflict with codes published later. |
