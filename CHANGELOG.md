# Changelog

## 1.2.0 — 2026-12-15

- Update the reviewed API contract and bundled snapshot to DokuKiste v13.95.6.
- Review 214 new operations since v13.80.0 against controller authorization: outgoing invoices, dunning, sales documents and templates, letter layouts, recurring invoices, ELSTER/EÜR, tax profiles, signatory, SKR special accounts, time tracking, calendar subscriptions and reminder-to-invoice suggestions (`GET /api/PdfFiles/{id}/linked-documents/reminder-suggestions`).
- Exclude public token-based signing links for external recipients; drop the removed issue-bot routes.
- The standard profile now covers 925 reviewed operations (1.1.0: 726), including the read-only reminder-to-invoice suggestions. No configuration migration is required; snapshot mode uses the bundled 13.95.6 contract.

## 1.1.0 — 2026-12-15

- Keep the bundled snapshot mirrored with the admin product: the request schemas of the admin-only writes `PUT /api/feature-modules` and `PUT /api/accounting/journal/{id}/accounts` follow DokuKiste v13.95.6. This product does not expose either operation; its policy, profile and available operations are unchanged.
- Reconcile the request schemas of eight reviewed standard operations with DokuKiste v13.95.6, additions only: banking transaction list and export (match-status and confidence filters, `absAmount`), calendar events (`includeExternal`), mail conversations (`onlyFlagged`), mail send, draft and send-later (`followupAfterDays`, `requestReadReceipt`) and e-invoice generation (invoice layout, document kind, tax categories, cash discounts, delivery, signatory and further optional invoice fields).
- Drop the three `issue-bot` routes that the API removed in v13.81.0. The standard profile now covers 726 reviewed operations; no operation is added or moved between profiles.
- Compatibility: instances older than v13.81.0 still serve `/api/issue-bot/*`. Those routes are no longer part of the reviewed policy, so this connector does not reach them in live or snapshot mode. Stay on 1.0.0 to keep using them against such an instance.
- Security and dependency maintenance since 1.0.0: fast-uri 3.1.9 (URI parsing and normalization), cross-spawn 7.1.1 (Windows command injection and command detection) and MCP server and development client 2.4.0.
- No configuration migration is required. Unreviewed API operations stay excluded; the remaining contract drift is tracked in issue #5.

## 1.0.0 — 2026-10-13

- Launch as a standalone public Minicon DokuKiste product under MIT.
- Current MCP SDK 2.3.1, live OpenAPI schemas and reviewed profile catalog.
- Correct document-detail routes and X-API-Key authentication.
- Separate standard/admin operations, read-only defaults and confirmed writes.
- Bounded binary/multipart transfers, behavioral tests, Docker, CI and release assets.
- Replace legacy PDF Management MCP implementations.
