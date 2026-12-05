# Threat model

What Brasier is designed to withstand, and where the boundaries are.

## In scope

- A compromised Brasier account should not yield shell on every server, because access levels and approvals gate actions.

- A leaked token is revocable and project-scoped.

- Data in transit is encrypted, and secrets are redacted before transmission.

- The agent cannot be silently upgraded to a higher level without an audit entry.

## Out of scope

- A root compromise of the server itself. An attacker with root can do anything, including tampering with the agent.

- Physical access.

- Your own application's vulnerabilities.

> Report a vulnerabilitySecurity reports go to the address on the trust page rather than the public issue tracker.
