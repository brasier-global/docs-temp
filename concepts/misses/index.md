# Misses

A miss is something that failed, or did not happen when it should have.

Misses are the failures: a request that returned an error, a backup that did
not run, a certificate that did not renew, a job that never fired. They are
counted, grouped and attributed.

## What counts as a miss

KindExample

Request5xx responses above the expected rate
ScheduledA cron job that did not start
RenewalA certificate that did not renew before expiry
BackupA backup that did not complete or verify

## Grouping

Misses are grouped by cause rather than by instance, so a thousand failed
requests from one broken dependency appear as one line with a count, not a
thousand rows.
