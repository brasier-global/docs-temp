# Rate limits

Per-token limits, reported in headers, with a retry hint.

## Headers

X-RateLimit-Limit: 600
X-RateLimit-Remaining: 587
X-RateLimit-Reset: 1735689600

## On 429

Honour Retry-After. Do not retry in a tight loop; the limit is
per token and per window, so a loop only extends the wait.

## Bulk reads

Use pagination and modest page sizes rather than large unpaginated reads.
