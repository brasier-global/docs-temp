# API overview

A REST API over the same data the dashboard uses, with tokens scoped to a project.

## Base URL

https://api.brasier.dev/v1

## Conventions

TopicDetail

FormatJSON in, JSON out
AuthAuthorization: Bearer <token>
VersioningPath version; breaking changes ship a new version
IdempotencyWrites accept Idempotency-Key

## First call

curl https://api.brasier.dev/v1/servers \
 -H "Authorization: Bearer $BRASIER_TOKEN"
