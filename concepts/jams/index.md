# Jams

A jam is something that is slow, stuck or saturated — not yet a failure, but the thing that becomes one.

Jams are the leading indicators. A disk at 94%, a queue that is draining more
slowly than it fills, a connection pool with no free slots: none of these are
outages, and all of them precede one.

## Examples

- CPU or memory sustained near saturation.

- Disk filling faster than it is being cleared.

- A worker pool with no free capacity.

- Requests queueing behind a slow dependency.

## How jams differ from misses

A jam is a resource under pressure. A [miss](../../concepts/misses/) is
something that should have happened and did not. Jams usually precede misses;
that ordering is what makes them useful.

> Thresholds are yoursDefaults are sensible for a single small server. On larger machines, tune them per project rather than accepting a global default.
