# Health

Health is a score from 0 to 100, and the reasons behind it. The number is the summary; the reasons are the product.

## What the score means

Health is computed from the things Brasier can actually observe on the server:
whether services are up, whether resources are saturated, whether requests are
failing, and whether anything changed recently that looks wrong. It is not a
synthetic uptime ping.

BandRangeReading

Healthy90–100Nothing needs you.
Degraded70–89Something is drifting. Worth a look this week.
At risk40–69A real problem is present or imminent.
Critical0–39Users are likely affected now.

## Always with reasons

A score on its own is not actionable, so every health figure carries the
findings that produced it. If the score dropped, you can see which check moved
and by how much.

> No data is not zeroA server that has not reported is shown as unknown, never as critical. Silence is its own finding.
