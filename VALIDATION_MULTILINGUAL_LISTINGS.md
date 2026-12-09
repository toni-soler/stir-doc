# Validation: listings in several languages

Branch `claude/multilingual-listings-mvp` in stir-backend, stir-frontend, stir-main and stir-doc. Design:
`MULTILINGUAL_LISTINGS.md`. Run on 2026-12-09 on the DEV VM, on an isolated stack (`stir-le`, removed with `down -v`).

| Gate | Result |
|---|---|
| `mvn verify` (Testcontainers PostgreSQL 17, Flyway from empty) | 350 tests, 0 failures. First run caught two real gaps in V30: `idax_admin` had INSERT on the new table (V17 rule) and it was missing from the audit coverage registry (V18); both fixed before merge. New: `ListingServiceTest` (languages kept, replaced, refused), `ListingRlsTest` (tenant isolation and locale check on `listing_translation`). |
| Frontend `npm test`, `npm run build`, `npm run i18n:validate` | 104 tests; build OK; 12 locales × 1122 keys |
| `scripts/multilingual_listings_e2e.py` (real HTTP) | 10/10 — view, search by a translation's words, edit keeps/replaces, four refusals, owner only, revision format unchanged. First run caught an HTTP 500 on update (lazy translations serialized after the transaction); translations are now loaded with the listing. |
| `scripts/structured_terms_e2e.py` (regression) | 19/19 |
| `scripts/browser_ui.py` (real browser, regression) | PASS |
| `scripts/manual_screenshots.py` | PASS; the create and listing screenshots retaken (es/en) |
| FreeFolk Market browser E2E against this STIR | 67/67, including publishing in two languages and reading in each |
