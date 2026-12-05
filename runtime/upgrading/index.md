# Upgrading

In-place upgrade, with a rollback path. No downtime for monitoring, and no re-enrolment.

## Upgrade

sudo brasier upgrade

The binary is replaced atomically and the service restarted. Credentials and
config are preserved; the server stays in its project.

## Pin a version

sudo brasier upgrade --version 1.4.2

## Roll back

sudo brasier upgrade --rollback

> Fleet upgradesFor many servers, upgrade in waves and watch health between them rather than restarting everything at once.
