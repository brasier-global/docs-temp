# Uninstalling

Remove the Runtime cleanly, including the service, the buffer and the credentials.

## Remove

sudo brasier uninstall --purge

Stops and disables the service, removes the binary, deletes
/etc/brasier and the local buffer, and revokes the server's
credentials.

## Without purging

Omit --purge to keep configuration, which is useful when
reinstalling on the same host.

> Revoke in the dashboard tooIf the server was connected, confirm it no longer appears under its project. An uninstall on a host you no longer control is not proof of removal.
