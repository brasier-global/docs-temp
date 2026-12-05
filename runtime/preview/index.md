# Preview what leaves your server

Before you connect, you can see exactly what would be transmitted. This is a real preview, not a summary.

Egress is the thing people want to know about before they trust an agent, so
it is answerable in one command.

## Run the preview

sudo brasier preview --payload

The command prints the exact JSON that the first report would contain, with
redaction applied, and exits without sending anything.

## What is in it

IncludedNever included

Hostname, kernel, distributionEnvironment variables
Service names and statesFile contents
Resource samplesPrivate keys, certificates' private material
Listening ports and their processesCommand lines of processes you mark sensitive

> Redaction is on by defaultSecrets are redacted before anything is sent. If a value looks like a credential, it is removed whether or not you configured a rule for it. See Secrets redaction.
