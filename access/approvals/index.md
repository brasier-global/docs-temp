# Approvals

An action is prepared, shown with its consequences, and run only when someone says yes.

## The flow

- The Copilot or a person proposes an action.

- Brasier shows the exact command, the server, and the expected effect.

- Someone with the right level approves or rejects.

- The action runs, and a receipt is written.

## Approval classes

At Agent level you can pre-approve classes of command — for example, service
restarts — so the Copilot can act without a per-action click. Everything outside
those classes still waits for a person.

> Keep classes narrowA broad approval class is an unapproved action with extra steps. Start with restarts and read-only diagnostics, and widen only with reason.
