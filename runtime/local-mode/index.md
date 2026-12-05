# Local mode

Installed and not connected, the Runtime serves a local dashboard and transmits nothing at all.

Local mode exists so you can evaluate Brasier, or run it on a machine that
must never talk to the outside, without a special build.

## Enable it

Local mode is the default when no credentials are present. To be explicit:

sudo brasier config set cloud.enabled false
sudo systemctl restart brasier

## See the dashboard

sudo brasier ui --port 8080

Then open http://localhost:8080, or tunnel it over SSH:

ssh -L 8080:localhost:8080 you@server

## What is missing

- History beyond the local buffer.

- Alerts and on-call.

- The Copilot and MCP.

- Cross-server views.

> Nothing to redactIn local mode there is no transmission, so redaction rules never come into play. They apply the moment you connect.
