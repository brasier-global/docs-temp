# Access levels

Four levels, set per server. You can lower one at any time, and there is a switch on the server itself.

An access level is the ceiling on what Brasier may do to a given server. It is
not a role for a person; it is a permission for the machine.

LevelWhat it allows

**Observe**Read-only. Brasier can see, not change.
**Operate**Approved fixes, each with a receipt.
**Console**An interactive terminal for you, recorded.
**Agent**The Copilot may run approved commands for you.

## Defaults

New servers start at Observe. Nothing is raised automatically. Raising a
level is an explicit act and is recorded in the audit log.

## Lowering is immediate

Lowering takes effect on the next command, not the next restart. The local
switch on the server takes precedence over anything set in the dashboard: if it
is off, remote action stops regardless of the level.

> Agent is the widest settingAt Agent level the Copilot can run approved commands without a person reading each one first. Use it on servers where that risk is acceptable, and keep the approval policy tight. See Approvals.
