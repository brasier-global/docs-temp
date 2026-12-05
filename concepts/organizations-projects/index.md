# Organizations and projects

An organization is the home for a team or a client. A project is a system inside it. Settings inherit downward, and every inherited value shows where it came from.

## The shape

Organization
└── Project
 ├── Servers
 ├── Tokens
 ├── Alerts
 └── Settings

## Why both exist

An agency needs one place per client and one place per system inside it. An
organization is the client; a project is the application. A solo operator can
use a single organization and a single project and never think about it again.

## Inheritance

Settings resolve organization → project → server. A value set at the
organization applies everywhere unless a project overrides it, and a server can
override that. Every inherited value displays its origin, so "why is this
different" always has an answer on screen.

## Audit

Changes at any level are recorded with the actor, the before and after, and
the time. See [Audit log](../../cloud/audit-log/).
