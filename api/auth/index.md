# Authentication

Bearer tokens, scoped to a project, with an expiry you choose.

## Header

Authorization: Bearer $BRASIER_TOKEN

## Scopes

ScopeAllows

readGET on project resources
writePOST and PATCH, subject to access level
adminTokens, settings and members

> Access level still appliesA token with write cannot exceed the server's access level. The narrower of the two wins.
