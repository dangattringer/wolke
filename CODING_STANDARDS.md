# Coding standards

Grows as conventions emerge. Rules here are checked by the `code-review` skill.

## Testing

- Test-first: write the failing API test (red), then make it pass.
- Tests go through the backend's HTTP API against a test Postgres, with Steampipe and Prowler replaced by recorded fixtures. Assert on API responses, not on internal functions or table shapes.
- The frontend is covered by the TypeScript type check and manual verification in v0.

## Migrations

- Create migrations with timestamped names (sqlx's default), so parallel branches never collide on a number.

## Done

A change is done when tests, `cargo fmt --check`, `cargo clippy` and the TypeScript type check pass, and the ticket's acceptance criteria are ticked.
