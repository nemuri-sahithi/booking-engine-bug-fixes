# Bug Fix Log – Khelbaadi Slot Booking

## Bugs fixed

| #   | Complaint(s) | Symptom (what people saw)                                     | Root cause (file, function, why it was wrong)                                                | Fix                                                                                                  | Test that proves it                                                                       |
| --- | ------------ | ------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 1   | C2           | Vijay Nagar did not show the 11 PM slot on Friday/Saturday.   | `src/slots.js`, `openHours()`: venue-specific late closing hours were not applied correctly. | Applied `lateClose` rules using the correct weekday abbreviation.                                    | `test/slots.test.js`: Vijay Nagar Saturday 23:00 slot                                     |
| 2   | C3           | Thursday 5 PM box cricket was charged ₹800 instead of ₹1,400. | `src/pricing.js`, pricing function: the peak-hour condition did not correctly include 5 PM.  | Corrected peak pricing to apply from 17:00 to before 23:00, and handled late pricing and surcharges. | `test/pricing.test.js`: weekday box cricket price                                         |
| 3   | C5           | Valid Indian mobile numbers with +91 were rejected.           | `src/phone.js`, `normalisePhone()`: country-code prefixes were not normalized correctly.     | Added support for +91, 91 and leading 0 formats, then validated and stored the 10-digit number.      | `test/my-rules.test.js`: one phone number may hold at most 2 slots, however it is written |

## The migration I added

File: `db/migrations/001_create_tables.sql`

It creates indexes on `holds.slot_id` and `holds.phone`, and creates the `bookings` table with booking reference, hold ID, slot ID, phone number, amount in paise and creation timestamp.

JavaScript checks alone cannot safely prevent double bookings when multiple requests arrive simultaneously. Database-level transaction and constraint handling is needed to protect shared booking data.

## Replay results

- Self-check day 2026-11-28: 81 responses differed from the expected results. Final mismatch summary: `81 response(s) differ from what was expected.`
- Proof day 2026-12-05: `fingerprint 7f397ba1b9`

## One thing I learned

I learned how small mistakes in time handling, pricing conditions and phone-number validation can affect a booking system. I also learned the importance of automated tests, database migrations and replay testing to identify problems and verify fixes.
