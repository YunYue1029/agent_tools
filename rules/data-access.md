---
paths:
  - "**/repositories/**"
  - "**/repository/**"
  - "**/models/**"
  - "**/db/**"
  - "**/database/**"
  - "**/migrations/**"
  - "**/services/**"
  - "**/usecases/**"
  - "**/*.sql"
---

# Data Access — one change, one transaction, one query per need

Applies when reading or writing the database. Tune the `paths` globs above to
this project's layout.

## Writes

- Writes that must succeed or fail together run in one transaction — create an
  order and its lines, move a balance, insert and update the counter. A failure
  halfway leaves nothing behind.
- Keep the transaction to the writes. No network calls, file I/O, or waiting
  on another service inside it; do those before it opens or after it commits.
- Use the project's transaction helper or unit-of-work if it has one.

## Reads

- Don't query inside a loop over rows you just loaded (N+1). Load the related
  rows in one query — a join, `IN (...)`, or the ORM's eager loading.
- Select what the caller uses. A list endpoint doesn't load every column and
  relation of every row.
- A list query has a limit, and the endpoint pages through it; no unbounded
  `SELECT` on a table that grows.

## Queries

- Values go in as parameters, never concatenated or interpolated into SQL — this
  includes column names built from user input, which are picked from an allow-list.

## Migrations

- A migration that has been applied anywhere beyond your machine is never
  edited. Change the schema with a new migration.
- A migration that drops or renames a column a running version still reads is
  split: add the new shape, move the code over, then remove the old one later.
