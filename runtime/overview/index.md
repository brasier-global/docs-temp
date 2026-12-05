# Runtime overview

One binary, one systemd unit, no dependencies. It watches the machine, understands what is running, and reports back.

## What it does

- Inventories services, containers, ports and processes.

- Samples resources and request behaviour.

- Runs checks and produces findings.

- Executes approved actions and records receipts.

## What it does not do

- It does not open an inbound port. All traffic is outbound.

- It does not store your data anywhere but the server, until you connect it.

- It does not change anything at Observe level.

> Free in local modeRunning the Runtime without connecting it to Cloud costs nothing and sends nothing. See Local mode.
