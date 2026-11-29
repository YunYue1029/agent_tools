---
paths:
  - "**/clients/**"
  - "**/client/**"
  - "**/integrations/**"
  - "**/adapters/**"
  - "**/gateways/**"
  - "**/services/**"
  - "**/jobs/**"
  - "**/tasks/**"
---

# External Calls — every call can hang, fail, or answer wrong

Applies when calling another service: a third-party API, another internal
service, a model provider, a webhook. Tune the `paths` globs above to this
project's layout.

- **Set a timeout** on every call. A library default of "wait forever" is a
  bug waiting for the day that service stalls.
- **Retry only what is safe to repeat** — reads, and writes the provider makes
  idempotent (an idempotency key, a PUT to a known id). Never retry a payment,
  a send, or a create blindly. Retries back off and stop after a few attempts.
- **Parse the response at the edge** into the project's own types (see
  `principle-guard-the-edges`). The provider's field names and quirks don't
  travel past the client.
- **Map its failures** into the project's own error handling in the client, so
  callers never catch the HTTP library's exceptions.
- **One client per service**, in one place. Base URL, auth, timeout, and retry
  policy live there; callers don't build requests to that service themselves.
