# Shipping Exception Tracker

One case queue for every shipment exception — clearance delays, delivery
exceptions, address issues, refused shipments, duties/taxes holds, and more —
with category, carrier status/reason, owner, follow-up date, and a dry-ice
flag on each case, sorted so the most urgent work surfaces first.

## Features
- KPI tiles: active cases, follow-ups due/overdue, dry-ice active, unassigned,
  waiting on carrier, active shipment value
- Search across case ID, quote/order ref, customer, and tracking
- Filter by category, status, carrier, and owner; active-only, dry-ice-only,
  and follow-up-due toggles
- Follow-up dates with due/overdue highlighting so nothing sits unnoticed
- Priority from a manual override, falling back to age + dry-ice + overdue rules
- Status workflow: Open → Waiting on carrier → Resolved / Returned-reshipped /
  Cancelled

## Categories
DELIVERY EXCEPTION · CLEARANCE DELAY · WEATHER / OPERATIONAL DELAY ·
NO UPDATED MOVEMENT · BUSINESS WAS CLOSED · ADDRESS ISSUES · STRANGE STATE ·
REFUSED · DUTIES & TAXES / PAYMENT · ATTENTION · DELIVERED – NOT RECEIVED

Carriers: FedEx and UPS (e.g. FedEx International Priority, UPS Next Day Air,
UPS Worldwide Saver).

## How the production version works
The original tool runs on Google Apps Script with a spreadsheet as the database.
Sheets:

| Sheet | Purpose |
|---|---|
| `cases` | One row per exception case (the queue) |
| `email_drop` | Inbound exception emails staged for intake |
| `archive_cases` | Closed cases moved out of the active queue |
| `imports` | Bulk-import staging |
| `reports` | Report outputs / snapshots |
| `settings` | Categories, statuses, and other configuration |
| `people` | Owners / assignees |

Case fields: `id`, quote/order ref, `customer`, `country`, `carrier`,
`tracking`, `category`, `status`, `priorityOverride`, `owner`, `opened`,
`nextFollowUp`, `delivered`, `dryIce`, `value`, `service`, `shipDate`,
`expectedDelivery`, `carrierStatus`, `carrierReason`, `caseRef`, `resolved`,
`updated`.

Time-driven triggers re-check open cases on a schedule, flag follow-ups coming
due, and send a daily digest of what still needs action. An HtmlService front
end renders the queue; edits write back to the sheet.

This repo is a standalone portfolio rebuild of that front end — same schema and
workflow, **fictional demo data only** (fake customers like "Example
University", fake tracking numbers), no company systems, data, or branding.
Status changes in the demo are in-memory only.

## Why I built it
Exceptions are where temperature-controlled shipments are won or lost. Carrier
sites show one shipment at a time; a single queue with owners, follow-up
dates, and dry-ice flags is what actually gets them closed before the product
is lost.

## Tech
Single-file HTML/CSS/JavaScript — no build step, no dependencies. Production
pattern: Google Apps Script + Sheets + scheduled triggers.
