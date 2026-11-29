---
paths:
  - "**/api/**"
  - "**/handlers/**"
  - "**/routes/**"
  - "**/views/**"
  - "**/controllers/**"
  - "**/middleware/**"
  - "**/errors/**"
  - "**/exceptions/**"
  - "**/usecases/**"
  - "**/services/**"
---

# API Errors — the project's convention first, this one only as a fallback

Applies when an endpoint, or code behind one, reports a failure. Tune the
`paths` globs above to this project's layout.

## The project's error handling wins

Before writing any error, look for what the project already has: an error or
exception base class, an error-code enum, a handler or middleware that turns
errors into responses, a response helper. If it exists, use it — raise its
errors, add new codes to its list, go through its handler — even where it
differs from the defaults below. Don't add a second shape alongside it.

Everything below applies only to a project with no convention of its own.

## Raise, don't respond

Code inside raises a typed error; one handler at the edge turns it into the
response (see `coding-style`). No handler or service builds an error response
by hand.

## One shape

Every error response has the same body:

```json
{ "error": { "code": "flow_not_found", "message": "Flow mq3x… does not exist." } }
```

- `code` is stable, `snake_case`, and what clients branch on. Changing it is a
  breaking change.
- `message` is for a person reading it; clients never parse it.
- A validation error adds `fields`, one entry per invalid field:
  `"fields": { "email": "must be an email address" }`.

## Status codes

| Status | When |
| --- | --- |
| 400 | The request is malformed or fails validation |
| 401 | Not authenticated, or the credentials are invalid |
| 403 | Authenticated, but not allowed to do this |
| 404 | The resource doesn't exist — or the caller may not know it does (see `api-security`) |
| 409 | Conflicts with the current state: a duplicate, a stale version |
| 422 | Well-formed and valid, but breaks a business rule |
| 500 | Anything unexpected |

## Unexpected errors

A 500 answers with a generic message and a request id. The exception, stack
trace, and context go to the log under that same id — never into the response.
