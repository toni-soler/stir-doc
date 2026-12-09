# Listings in several languages

A listing can be written in several languages. Its `title` and `description` are its text in its **default
language** (`defaultLocale`); `translations` hold the same text in other languages. A reader sees their language if
the owner wrote it, and the default text otherwise, with a note saying so. Search finds a listing by the words of
any of its languages.

## Contract (additive; `CATALOG_CONTRACT_VERSION` stays 1)

- `ListingRequest` gains `defaultLocale` (`[a-z]{2,3}(-[A-Z]{2})?`) and `translations: [{locale, title, description}]`
  (at most 12). A request that states neither keeps the listing's current languages, so a client that does not know
  them never erases them by editing a title. `catalog-client.js` always sends both; an empty list removes them.
- Refused with 400: translations without a default language, a language twice, a translation in the default
  language, a blank title or description, an unknown code.
- `ListingView` gains `defaultLocale` (null for listings published before languages were stated) and
  `translations` (ordered by locale).
- `catalog-client.js` exports `LISTING_LANGUAGES`, `listingLanguage(locale)` (the language a UI locale speaks:
  `pt-BR` → `pt`, `en-GB` → `en`, the Shell's `jp` → `ja`), `localizedListing(listing, locale)` and
  `listingInLanguage(listing, language)`. STIR's own UI uses them; a distribution may too.

## Storage

`stir.listing.default_locale` and `stir.listing_translation (tenant_id, listing_id, locale, title, description)`,
forced tenant RLS, foreign key to the listing (V30). Written only by `ListingService` for the listing's owner, under
the same lock, version check and `ACTIVE` rule as any edit.

Translations are **not** part of `listing_revision`: revisions freeze the comparable properties that feed reference
evidence (`MULTI_SOURCE_VALUE_EVIDENCE.md`), and a translation only restates the default text. The revision format
stays `STIR-LISTING-REVISION-JCS-2`.

## Validation

See `VALIDATION_MULTILINGUAL_LISTINGS.md`.
