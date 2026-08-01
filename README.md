# Travel Booking Inbox → Itinerary & Expenses

An Activepieces automation that turns scattered flight, hotel, and cab booking
confirmation emails into a single, clean itinerary, calendar events with
travel buffers, and an expense log — automatically, as bookings arrive or change.

Built for the Gravity AI Intern take-home assignment (Travel Admin Organizer track).

## What it does

Every trip scatters booking confirmations across an inbox. This agent:

1. Watches Gmail for new booking-related emails
2. Uses AI to classify whether an email is actually a travel booking, and if so extracts structured details (vendor, confirmation number, dates, cost, status)
3. Routes the booking based on whether it's **new**, **changed**, or **cancelled**
4. Compiles everything into a chronological itinerary and expense log in Google Sheets
5. Creates a calendar event for each booking, with buffer time built in before and after
6. Remembers what it has already processed, so re-runs don't create duplicates

## Architecture

```
Gmail (New Email trigger)
        │
        ▼
Extract Structured Data (AI, schema-based classification + extraction)
        │
        ▼
   Router: is_travel_booking?
   ├── false → Otherwise (no-op)
   └── true  → Router: new / changed / cancelled
                ├── new      → find-or-create Spreadsheet → find-or-create
                │              "Itinerary" & "Expenses" worksheets →
                │              Add Row (itinerary) → Add Row (expenses) →
                │              Create Calendar Event (with buffer) →
                │              Put (Storage: mark as processed)
                ├── changed  → Find Row (by confirmation number) → Update Row
                └── cancelled→ Find Row (by confirmation number) → Delete Row
```

## Design decisions

**Schema-based extraction over raw prompting.** The AI step uses a defined
output schema (`is_travel_booking`, `booking_type`, `vendor`,
`confirmation_number`, dates, cost, `status`, etc.) rather than asking a model
to freehand JSON in a text prompt. This avoids inconsistent formatting (e.g.
markdown code fences wrapping the JSON) and gives a reliable
`is_travel_booking` boolean to gate the rest of the flow on, so non-booking
emails that happen to match the subject filter are ignored cleanly instead of
producing garbage rows.

**Nothing is hardcoded.** The spreadsheet and worksheets are found-or-created
at runtime rather than pointing at a fixed spreadsheet ID. This means the
agent is portable to a new user or a fresh account with no manual setup step,
per the "never hardcode anything" guideline — a value that changes from user
to user (in this case, which spreadsheet to use) is asked for once and bound
across every step that needs it, rather than typed in during testing and
left there.

**It remembers.** A Storage step records each processed confirmation number
so the same email can't create duplicate itinerary/expense rows or duplicate
calendar events if the trigger ever re-fires on the same message.

**Calendar buffers.** Events are created with lead time before departure and
trailing time after arrival, rather than an exact-duration block, since the
real use case (getting to/from an airport or hotel) needs padding that a
literal start/end timestamp doesn't capture.

## How to run it

1. Import `Travel_Booking_Inbox___Itinerary___Expenses.json` into an
   Activepieces instance (self-hosted or cloud).
2. Reconnect the three integrations under their respective steps:
   - Gmail (trigger)
   - Google Sheets (itinerary/expense steps)
   - Google Calendar (event creation step)
   The connection references in the exported file are placeholder IDs and
   will not resolve until you connect your own accounts.
3. On first run, provide/confirm the spreadsheet to use when prompted (the
   agent will create "Itinerary" and "Expenses" tabs inside it if they don't
   already exist).
4. Publish the flow.

## Known limitation

This was built and tested against a hosted grading platform (Gravity) whose
automated test harness did not reliably pass live trigger content into the
first action during scoring runs, despite the same trigger and AI step
correctly resolving real email data when tested directly in Activepieces.
This was reproduced consistently across three independently built versions
of this flow (different AI approaches, different data structures) and
reported to the platform's team with evidence from each run. The flow logic
itself — verified step by step in Activepieces — works as intended against
real Gmail data.
