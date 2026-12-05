# Sign-in problems

Passkeys, recovery and the two-host split between the marketing site and the app.

## The two hosts

Product pages live on the main domain; signing in happens on the
dash. subdomain. If a sign-in link appears to do nothing, check you
are on the dash host.

## Passkeys

Passkeys bind to the domain they were created on. A passkey made on one host
will not appear on another.

## Recovery

Use the recovery flow from the sign-in page. Recovery codes are single-use;
generate a fresh set after using one.
