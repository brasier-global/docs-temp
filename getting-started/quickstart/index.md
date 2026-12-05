# Quickstart

Install the Runtime on a server, connect it to a project, and see your first results within a couple of minutes. Nothing you do here changes the server: the first run only reads.

## Before you begin

- A Linux server you can SSH into, with sudo.

- A Brasier account. The trial does not need a card.

- Outbound HTTPS from the server. If it is behind a strict egress policy, read
Preview what leaves your server first.

## 1. Create a project

Sign in and create an organization if you do not have one, then a project
inside it. A project is the thing servers, tokens, alerts and settings belong to.

## 2. Install the Runtime

One command on the server. It installs a small agent, writes a config file,
and starts as a systemd unit.

curl -fsSL https://get.brasier.dev | sudo sh

## 3. Connect it

Either approve a code in the dashboard, or use a project token for automation.

sudo brasier login

The command prints a short code. Paste it into the dashboard when prompted.
The server now belongs to the project you chose, at the access level you set.

## 4. Watch the overview fill in

Within about a minute the dashboard shows health, resources, services, open
ports and recent changes. If nothing arrives, see
[Connectivity](../../troubleshooting/connectivity/).

## What you have now

- A server reporting health and inventory.

- Read-only access. Nothing can be changed yet.

- An audit record of the install and the connection.

> NextRaise the access level when you want Brasier to act — see Access levels. Then try asking the Copilot why something is slow.
