# Common issues

The problems people actually hit, and the one command that diagnoses each.

## Start here

sudo brasier doctor

It checks the service, credentials, connectivity, clock skew and config
validity, and prints what to do next.

SymptomUsuallyFix

No data in dashboardOutbound blocked, or token revoked[Connectivity](../../troubleshooting/connectivity/)
Health shows unknownServer stopped reportingCheck the service is running
Actions greyed outAccess level too low[Raise the level](../../access/access-levels/)
Login code rejectedClock skewEnable NTP
