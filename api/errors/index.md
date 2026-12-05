# Errors

One error shape, with a code you can branch on and a message a human can read.

## Shape

{
 "error": {
 "code": "access_level_exceeded",
 "message": "Server srv_123 is at observe level; restart requires operate.",
 "request_id": "req_9f2c"
 }
}

## Codes

StatusCodeMeaning

400invalid_requestMalformed body or parameter
401unauthenticatedMissing or bad token
403forbiddenScope does not allow it
403access_level_exceededServer level is lower
404not_foundNo such resource in this project
409conflictState changed; retry
429rate_limitedSee Retry-After

Quote request_id in support requests; it ties the call to the log.
