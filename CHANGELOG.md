# Changelog

## Unreleased

- Keep the bundled snapshot mirrored with the admin product: the request schemas of the admin-only writes `PUT /api/feature-modules` and `PUT /api/accounting/journal/{id}/accounts` follow DokuKiste v13.95.6. This product does not expose either operation; its policy, profile and available operations are unchanged.

## 1.0.0 — 2026-10-13

- Launch as a standalone public Minicon DokuKiste product under MIT.
- Current MCP SDK 2.3.1, live OpenAPI schemas and reviewed profile catalog.
- Correct document-detail routes and X-API-Key authentication.
- Separate standard/admin operations, read-only defaults and confirmed writes.
- Bounded binary/multipart transfers, behavioral tests, Docker, CI and release assets.
- Replace legacy PDF Management MCP implementations.
