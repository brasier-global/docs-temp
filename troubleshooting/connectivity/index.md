# Connectivity

The server is installed but nothing arrives. Work down this list.

## 1. Is the service running?

sudo systemctl status brasier
sudo journalctl -u brasier -n 50 --no-pager

## 2. Can it reach Cloud?

sudo brasier doctor --network

It tests DNS and an outbound HTTPS request. If your egress policy is
allow-list based, permit the documented host.

## 3. Are the credentials still valid?

sudo brasier status

A revoked token shows here before it shows in the dashboard.

## 4. Is the clock right?

TLS and signed requests fail quietly on a skewed clock. Enable NTP.
