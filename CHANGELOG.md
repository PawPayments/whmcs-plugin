# Changelog

The section of each version is the text of its GitHub Release.

## 2.2.0 — 2026-12-18

- Crypto Deposit addon: a deposit is credited only when its amount is a plain decimal number; one written otherwise, such as "1e3" or "12,50", is refused and logged (it was credited as 1000 or 12).
- The checkout and Crypto Deposit callbacks each accept only notifications for their own payments: an invoice payment is never credited as a deposit, and a deposit is never booked on an invoice (answered 409).
- A signed notification whose body is not a JSON object is answered 400; it was an error 500, which the sender retried.
- An "Invoice TTL" outside what PawPayments accepts (5 minutes to 24 hours) is used as the nearest of the two, and one that is not a number as an hour; such a setting made every payment link fail.
- Bundled PHP SDK 2.2.0.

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
