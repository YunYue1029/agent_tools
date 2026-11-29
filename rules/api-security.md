---
paths:
  - "**/api/**"
  - "**/handlers/**"
  - "**/routes/**"
  - "**/views/**"
  - "**/controllers/**"
  - "**/usecases/**"
  - "**/services/**"
  - "**/middleware/**"
  - "**/auth/**"
  - "**/config/**"
---

# API Security — check the record, not just the login

Applies when writing an endpoint, a use case behind one, or the config it reads.
Tune the `paths` globs above to this project's layout.

## Authorization is per record

Being logged in is not permission. Every read, update, or delete of a record
by id checks that this user may act on *that* record — it belongs to them, to
their tenant, or their role allows it.

- Scope the query itself (`WHERE id = ? AND owner_id = ?`) rather than loading
  the record and remembering to compare afterwards.
- A record the user may not see answers the same as one that doesn't exist, so
  ids can't be probed.
- Use the project's existing auth and permission helpers; don't write a second
  way to check the same thing.
- Fields a client may set are listed explicitly. Never pass the request body
  straight into a create or update — that is how `role`, `owner_id`, or
  `is_admin` get set by the caller.

## Secrets

- Secrets come from environment variables or the project's secret store, read
  in the config layer. Never a literal in code, a test fixture that ships, or
  a default value that works in production.
- A missing secret fails at startup, not on the first request that needs it.

## Logs

Never log passwords, tokens, API keys, session cookies, full request bodies of
auth endpoints, or personal data. Log the user or record id instead.

## Errors

Report failures through the project's own error handling. A response never
carries a stack trace, a SQL statement, or an internal path.
