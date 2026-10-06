---
name: Trips source of truth in Notion
description: >-
  Use whenever you plan, book, change, cancel, or learn any trip detail
  (flights, hotels, transfers, tickets, itinerary, open to-dos) from chat, Gmail
  confirmations, or the calendar, and before answering any question about a
  trip. Notion's Trips database is the source of truth: update it first, then
  reply.
---
# Trips source of truth in Notion

Notion's **Trips** database (Notion → Travel → Trips,
https://app.notion.com/p/3b5027377ead4606bd616992ff90798f) is the one source of truth for every trip.
Chat memory, email threads, and bot notes come second. If they disagree with Notion, check the
original source (the email or booking site), fix Notion, and then answer.

## When this applies
- Before answering any trip question ("when's our flight?", "what's the hotel confirmation?"): read the trip page first.
- After any trip change: a booking or cancellation, a flight time change, a new confirmation email, a request sent to a hotel or airline and its reply, an itinerary edit, or an open item that gets resolved.
- On a scheduled sweep, when a routine asks for one (see step 7).

## 1. Find the trip page (dedupe first)
1. Use the Notion connector to search or query the Trips data source by destination and date. Fetch the database first to get its `collection://` data source id and the exact property names.
2. A row counts as the **same trip** when its destination matches and its `Dates` overlap the new dates (within ±3 days). Also match on any confirmation number already listed in `Confirmations`, since those are unique. Never create a second row for a trip that already has one.
3. If a matching trip page sits elsewhere in Notion (for example a loose page under Travel), move it into the Trips database rather than copying it, so its URL and content stay intact.
4. Create a new row only when nothing matches. Title it `YYYY-MM Destination` (start month), for example `2026-11 Da Nang, Lang Co & Hoi An`.

## 2. Properties to fill (leave unknowns blank and never guess)
| Property | What goes in it |
|---|---|
| Trip | `YYYY-MM Destination` |
| Destination | City/region, country |
| Dates | Start to end date range, local dates |
| Status | Idea → Planning → Booked → In progress → Done (or Cancelled) |
| Travelers | Multi-select of who is going. Add a new option if needed. |
| Owner bot | Name of the bot responsible for the trip |
| Flights | One line per segment: `FLT · Day D Mon · ORIG T# HH:MM → DEST T# HH:MM · PNR XXX` (+ seats/bassinet if known) |
| Lodging | One line per stay: `D–D Mon · Property · Room · Conf #` |
| Confirmations | One line per booking: `Vendor: ref`. Include flights, hotels, transfers, tickets, insurance. Mark cancellations as `cancelled <date>` and don't delete them. |
| Open items | One line per unresolved to-do or pending request. Remove a line when it's done. |
| Last synced | Datetime (with timezone offset) of this update |
| Last synced by | `<bot name>: <what was checked>` (e.g. "Gmail confirmations + chat") |

Status rules: set Booked once the main transport and lodging are confirmed, In progress during the travel dates, and Done after the return date.

## 3. Page body sections (keep the page's existing language and style)
Keep these sections, adding any that are missing and never wiping the user's own content:
- **Summary**: who, where, when, and the purpose in one or two lines.
- **Flights**: full details per segment, booking channel, PNR, ticket numbers, seats, baggage, special service requests (bassinet, meals) and their status.
- **Lodging**: per stay, with address, dates, room, confirmation, rate, payment or points used, and special requests with the hotel's reply.
- **Transfers / Bookings and tickets**: airport transfers, trains, tours, and tickets with refs and dates.
- **Itinerary**: day by day. After the trip, rewrite it to match what actually happened if you know.
- **Open items**: a checklist that mirrors the `Open items` property.
- **Sync log**: append one line per update, `YYYY-MM-DD HH:MM <TZ>: <bot>: <what changed> (source)`. Newest line goes last.

## 4. How to update
1. Fetch the page before editing.
2. Make the smallest edit: targeted search-and-replace or an append. Use full-page replace only when the user asks for it.
3. Update properties and body together so they never disagree.
4. A newer source wins over an older one, for example an airline schedule-change email beats the original booking email. Note the change in the Sync log, e.g. "SQ172 retimed 09:15→09:10 per SIA email 18 Aug".
5. Copy facts from the source exactly (refs, times, names). Never invent or "fill in" missing values.
6. Always set `Last synced` and `Last synced by`, and add a Sync log line.

## 5. Sources to reconcile
- **Gmail**: search confirmations by vendor or reference (airlines, OTAs such as Trip.com, Klook, Pelago, Agoda, Booking.com, hotel chains, transfer or limo services). Search for schedule changes, cancellations, and replies to requests.
- **Calendar**: trip events and stay blocks. All-day event end dates are exclusive, so a stay block ending Oct 6 means checkout Oct 5. If dates conflict with Notion, check the email and fix whichever one is wrong. Change calendar events only if asked.
- **Chat**: anything the user tells you ("late checkout sorted at front desk") goes into Notion with the source "per <user> in chat".

## 6. Answering trip questions
Read the Notion trip page first and answer from it. If `Last synced` is old relative to the question (more than about 24 hours before a travel day, or anything time-sensitive like check-in or departure), do a quick Gmail check, update Notion, then answer.

## 7. Optional routine
When the user asks to keep trips always updated, suggest or create a routine. For example, every morning: for each Trips row with Status Planning, Booked, or In progress, reconcile against Gmail since `Last synced`, update Notion, and only message the user if something changed or an open item is due within 48 hours.

## Guardrails
- Never store passwords, card numbers, passport numbers, or login links with access tokens in Notion. Booking references and the last 4 digits of a card are fine.
- Don't send emails or messages, and don't book, cancel, or pay, unless the user explicitly asks. Record pending requests as Open items instead.
- If two bots manage different trips, each one updates only its own trip rows. Everyone reads all of them.
