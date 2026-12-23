# Changelog

All notable changes to `sharpapi/php-invoice-parser` will be documented in this file.

## 1.1.1 - 2026-12-23

- Fixed: v1.1.0 posts to `/invoice/parse`, which returns 404. This release posts to `/finance/parse_invoice` again (the fix released as 1.0.1 but never in a higher version).
- Allow Guzzle 8 (`guzzlehttp/guzzle` `^7.8.2|^8.0`), so the package installs in a new Laravel 13 app without downgrading Guzzle.
- Docs: added a Links section with the product page, related APIs and the company behind SharpAPI.

## 1.0.1 - 2026-02-25
- Fix API endpoint path from `/invoice/parse` to `/finance/parse_invoice`.

## 1.0.0 - 2026-02-02
- Initial release: Pure PHP client for SharpAPI Invoice Parser.
- Provides `InvoiceParserClient` with `parseInvoice()` and supports polling via core client.
- Added README with usage examples and full response example.
