# Webhooks

Signed POSTs when something happens, so you do not have to poll.

## Events

EventFires when

incident.openedA confirmed problem starts
incident.resolvedIt clears
finding.createdA check turns something up
server.silentA server stops reporting

## Verifying

Each request carries a signature header computed over the raw body with your
endpoint secret. Verify before parsing.

> Verify, then parseVerify the signature against the raw bytes. Parsing and re-serialising first will break the signature.
