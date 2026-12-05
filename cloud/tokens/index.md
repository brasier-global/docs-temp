# Tokens

Create tokens inside a project. Each has a purpose, a scope and an expiry.

## Kinds of token

TokenUsed for

EnrolmentConnecting servers without an interactive login.
APICalling the REST API from your own tooling.
MCPLetting an assistant read your data.

## Create one

Project → **Tokens** → **New token**. Choose the
kind, scope and expiry. The value is shown once; store it then.

## Revoke

Revocation is immediate. Servers already enrolled keep reporting until they
re-authenticate, so revoke and then rotate on the host if a token leaked.

> Treat tokens as passwordsNever commit one. If a token may have been exposed, revoke it before investigating — rotation is cheap, and an audit after the fact is not.
