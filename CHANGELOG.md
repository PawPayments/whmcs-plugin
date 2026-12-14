# Changelog

The section of each version is the text of its GitHub Release.

## 2.1.1 — 2026-10-11

- Payments are checked against the PawPayments invoice they were made for, including partial payments and "Convert To For Processing".
- A repeated notification is never booked twice; a later payment on the same invoice books only the difference.
- Crypto Deposit addon: deposits in the client's currency, the addon's own API key works, and the page loads when the key comes from the gateway.

## 2.0.3 — 2026-08-28

- An invoice is booked at the amount it was issued for, so it no longer stays Unpaid over a few cents.
- An underpaid invoice stays open, so the client can pay the rest.

## 2.0.2 — 2026-07-29

- The payment link is no longer kept in the invoice notes: clients don't see it on the invoice or PDF, and existing notes are kept.

## 2.0.1 — 2026-06-02

- Bundled PHP SDK 2.0.1.

## 2.0.0-p1 — 2026-05-21

- Bundled PHP SDK 2.0.0-p1.

## 2.0.0 — 2026-05-18

- First release: invoice checkout on the PawPayments payment page and the Crypto Deposit addon for balance top-ups.
