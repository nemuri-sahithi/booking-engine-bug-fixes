# Khelbaadi Slot Booking – Booking Engine Bug Fixes

A Node.js-based sports slot booking engine for managing venue availability, pricing, customer phone numbers, and booking requests.

This project focuses on identifying and fixing bugs in an existing booking engine as part of the Torodo Full Stack Development Task 2.

## Project Overview

The booking engine manages sports venue slots and allows customers to:
- View available sports slots.
- Check slot pricing based on time and venue rules.
- Hold and confirm bookings.
- Validate Indian mobile phone numbers.
- Manage booking availability and restrictions.

## Bugs Fixed

| # | Issue | File | Fix |
|---|---|---|---|
| 1 | Vijay Nagar's 11 PM slot was missing on Fridays and Saturdays. | `src/slots.js` | Corrected late-night venue closing logic. |
| 2 | Thursday 5 PM box cricket was charged ₹800 instead of ₹1,400. | `src/pricing.js` | Corrected peak-hour pricing conditions. |
| 3 | Valid Indian mobile numbers with +91 were rejected. | `src/phone.js` | Added Indian phone number normalization. |

## Technologies Used

- JavaScript
- Node.js
- SQL
- Git and GitHub
- Automated testing with Node.js test runner

## Project Structure

```text
starter/
├── data/
├── db/
│   └── migrations/
├── docs/
├── public/
├── src/
│   ├── ist.js
│   ├── phone.js
│   ├── pricing.js
│   ├── slots.js
│   ├── venues.js
│   └── routes.js
├── test/
├── tools/
├── BUGLOG.md
├── package.json
└── README.md
```

## Getting Started

### Prerequisites
- Node.js
- npm

### Installation

Clone the repository:

```bash
git clone https://github.com/nemuri-sahithi/booking-engine-bug-fixes.git
```

Navigate to the project directory:

```bash
cd booking-engine-bug-fixes
```

Install dependencies:

```bash
npm install
```

### Run the Tests

```bash
npm test
```

### Run the Demo

```bash
npm run demo
```

### Run Replay Tests

Self-check replay:

```bash
npm run replay -- data/replay-2026-11-28.jsonl
```

Proof-day replay:

```bash
npm run replay -- data/replay-2026-12-05.jsonl
```

## Test Results

After the implemented fixes:

- Total tests: 39
- Passed: 29
- Failed: 10

The three targeted bug areas were verified with passing automated tests. Some unrelated booking-engine tests remain failing and are documented in `BUGLOG.md`.

## Database Migration

Migration file:

`db/migrations/001_create_tables.sql`

The migration creates booking-related database structures, including indexes for slot and phone lookups and a bookings table.

## Evidence and Documentation

- `BUGLOG.md` – Bug symptoms, root causes, fixes, and test references.
- `replay-output/` – Replay summaries and test evidence.

## GitHub Repository

[Booking Engine Bug Fixes](https://github.com/nemuri-sahithi/booking-engine-bug-fixes)

---

**Project completed as part of Torodo Full Stack Development Task 2.**
