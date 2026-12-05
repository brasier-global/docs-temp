# FAQ

The questions that come up before someone installs anything.

### Does it need root?

Installing does. The service itself runs as a dedicated user, and at Observe
level it only reads.

### What leaves my server?

Inventory, resource samples and check results, with secrets redacted. Run
brasier preview --payload to see the exact bytes.

### Can I run it without the cloud?

Yes. Local mode is free and transmits nothing. See
[Local mode](../../runtime/local-mode/).

### What happens if Brasier is down?

Your servers are unaffected; the Runtime buffers locally and catches up. The
agent is not in the request path of your application.

### Can it fix things automatically?

Only at Agent level, only within approval classes you define, and every
action leaves a receipt with an undo.

### Which plan do I need for MCP?

Guard and above.
