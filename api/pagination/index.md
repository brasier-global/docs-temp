# Pagination

Cursor-based, stable under writes.

## Request

GET /v1/servers?limit=50&cursor=c_9f2c

## Response

{
 "data": [ ... ],
 "next_cursor": "c_a41b",
 "has_more": true
}

Keep calling with next_cursor until has_more is
false. Cursors are opaque; do not parse them.
