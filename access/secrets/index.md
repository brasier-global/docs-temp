# Secrets redaction

Credentials are stripped before anything is sent. The rules are visible, and you can add your own.

## Default rules

- Environment variables are never transmitted.

- Values matching common credential shapes are removed.

- Private key material is removed.

- File contents are not collected.

## Add your own

sudo brasier config set redact.extra '["(?i)internal-token=\\S+"]'

## Check the result

Run brasier preview --payload after changing rules. The preview
applies them, so what you see is what would be sent.
