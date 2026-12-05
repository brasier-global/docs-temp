# Findings

A finding is a specific issue a check turned up, with the evidence and a recommended next step.

Findings come from checks: posture, exposure, configuration, resource and
version checks. Each finding has a severity, the evidence that produced it, and
a recommendation.

## Anatomy of a finding

FieldMeaning

SeverityHow much it matters, from informational to critical.
EvidenceThe observation itself — a config line, a port, a version.
RecommendationWhat to do, in one step if possible.
ReceiptIf acted on, what changed and how to undo it.

## Findings are not incidents

A finding is a potential problem. An [incident](../../concepts/incidents/)
is a confirmed one with a timeline. Not every finding becomes an incident, and
that is the point: most are fixed before they do.
