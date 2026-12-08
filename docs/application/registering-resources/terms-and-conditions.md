# Terms and conditions

The terms and conditions of an offer have three sections: service levels, commitments & penalties, and termination. Each section has an **Adopt dataspace template** button, which fills it from the Dataspace template or from your offer template (see [Offer template](./offer-template.md)).


## Service levels (SLA)

The service levels are what you guarantee as a provider: how often your offer is available, how fast it responds, how often the data is updated and how to reach your support. Hover over the "i" icon next to a field to read its explanation.

| Field | Mandatory | What it is |
| --- | --- | --- |
| Delivery deadline | yes | The maximum delay between the signature of the contract and the first moment the resource is available for the consumer |
| Availability / uptime | yes | The percentage of time the resource is guaranteed to be up and reachable. For example, 99.9% allows about 43 minutes of downtime per month |
| Update frequency | yes | How often the data is refreshed or the service updated, from real-time streaming to a static resource that is never updated |
| Response time | yes | The maximum response time of your service or API, and how it is measured (average, 95th or 99th percentile) |
| Availability time window | yes | The hours during which the resource is guaranteed to be available: 24/7, business hours (5 days × 8 hours) or extended hours (5 days × 12 hours) |
| Retention period | yes | How long the data is kept after the end of the contract before it is deleted |
| Availability period | yes | How long the data stays accessible to the consumer once delivered: for the session only, a fixed duration, the whole contract or until consent is withdrawn |
| End of support date | yes | The date from which support (assistance, fixes, updates) ends, even if the resource remains accessible |
| End of life date | yes | The date from which the resource is decommissioned and is no longer accessible |
| Support channels | yes | The channels through which the consumer can reach your support. You can select several |
| Support service hours | yes | The hours during which your support team handles requests |
| Support severity level | yes | The target response time of your support for each severity, from critical (service down) to low (minor issue or question) |
| Measurement / monitoring method | no | How the indicators above are measured or monitored: tool used, frequency, reporting |
| SLA note | no | A free note for special cases or details not covered by the fields above |

## Commitments & penalties

A commitment ties a service level to a threshold, for example availability below 99% over a month. When the threshold is crossed, the consequence of the rule applies. Each rule is numbered (Commitment 1, and so on).

| Field | Mandatory | What it is |
| --- | --- | --- |
| Commitment concerned | yes | The service level covered by the rule: availability / uptime, response time, delivery deadline or support service hours |
| Trigger threshold | yes | The condition under which the commitment is considered not met: an operator and a value (for example availability below 99.5%), a value outside the agreed window, or a deliverable not delivered |
| Type of consequence | yes | What happens when the commitment is not met: service credit, discount, refund, fee waiver, suspension, termination, fixed compensation, or a cure period followed by escalation |
| Penalty amount | yes | The amount or percentage applied, and its basis (period fee, total value, fixed amount, credit days or per incident). The available bases depend on the type of consequence |
| Penalty / liability cap | yes | The maximum total of the penalties and the overall liability ceiling: a percentage of the monthly fee, of the annual fee or of the total contract value, a fixed cap, or no cap |
| Measurement period | yes | The period over which a breach is assessed: per incident, per calendar period (day, week, month or quarter), over a rolling 30 or 90-day window, or over the whole contract |
| Claim procedure & deadline | yes | How the penalty is obtained (automatic credit, formal claim or support ticket) and the deadline, in days after the breach, to claim it |
| Penalty note | no | A free note for special cases |

## Termination

The termination conditions define how either party can end the contract before its term: at any time with notice (for convenience), or after repeated breaches (for cause).

| Field | Mandatory | What it is |
| --- | --- | --- |
| Termination for convenience | yes | The right for a party to end the contract before its end date, without having to give a cause (yes or no) |
| Notice period for early termination (days) | yes | The number of days in advance the other party must be informed |
| Threshold for automatic termination | yes | The number of SLA breaches or penalty events needed before a termination for cause is triggered |
| Notice period for termination for cause | yes | Immediate termination (no notice) or a notice period of a set number of days |
| Notice period for termination for cause (days) | yes | The number of days of notice before a termination for cause takes effect |
| Termination on regulatory / security incident | yes | Whether the contract ends automatically if a regulatory finding or a security breach is confirmed: immediately, after a notice period, or assessed case by case |
| Regulatory / security notice period (days) | yes | The number of days of notice before the contract ends after a confirmed finding or breach |
| Cumulative penalty cap termination | yes | Whether reaching the cumulative penalty cap defined in the commitments lets the contract be terminated |
| Suspension as intermediate step | yes | Whether access is first suspended, giving you time to fix the breaches, before the contract is terminated |
| Suspension duration (days) | yes | The number of days the suspension lasts before the termination takes effect, if the breaches are not remedied |

