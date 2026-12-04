# Changelog

## Unreleased

- Review `GET /api/PdfFiles/{id}/linked-documents/reminder-suggestions` (DokuKiste v13.90.0+) as a read-only standard operation, with an authorization matrix entry. It suggests the original invoices for a reminder; linking stays the existing confirmed write.
- Add MCP-to-HTTP boundary tests for the suggestion read and the confirmed reminder link.

## 1.0.0 — 2026-10-13

- Launch as a standalone public Minicon DokuKiste product under MIT.
- Current MCP SDK 2.3.1, live OpenAPI schemas and reviewed profile catalog.
- Correct document-detail routes and X-API-Key authentication.
- Separate standard/admin operations, read-only defaults and confirmed writes.
- Bounded binary/multipart transfers, behavioral tests, Docker, CI and release assets.
- Replace legacy PDF Management MCP implementations.
