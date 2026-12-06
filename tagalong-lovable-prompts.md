# Tagalong dashboard: Lovable prompt set (v1, beta)

Optional add-on. The WhatsApp chat stays the product. This is a read-only page the operator can send the traveler as a link once his itinerary is confirmed. The traveler never types into it, uploads to it, or logs in.

## How this is designed

**Build the app once, change only data afterward.** The whole dashboard reads one file, `src/data/trip.json`. Prompt 1 builds the app with sample data, including a disruption mode that stays hidden until the data turns it on. Every later change (first real itinerary, a flight delay, a Plan B, end of trip) is the same short prompt: "replace this one file." That keeps Lovable from rewriting working code and keeps each change fast.

**You can build it before the traveler sends anything.** Run Prompts 1 to 3 today with the sample data and check it on your phone. When his itinerary is confirmed, do one data swap (Prompt 4).

**Claude makes the JSON, Lovable only displays it.** Use the Claude Project prompt in Part D to turn the current trip file into JSON. Never hand-write it.

## Decisions to make first (nothing here is assumed)

| # | Decision | Why it matters |
|---|---|---|
| 1 | Does the traveler agree to a link-based page? | He chose WhatsApp-only intake. Ask in the chat before sending a link. |
| 2 | Public link or invite-only? | Per Lovable's docs (checked Dec 1, 2026): published apps are public by default on Free and Pro. Invite-only needs the invitee to log in and allows up to 10 invitees on Free and Pro. There is no password on a published app. A public link works for anyone who has it, so keep the data neighborhood-level (the schema already does). If you want him to just tap and see it, public is the only frictionless option. |
| 3 | WhatsApp number for the "Message us" button | Set in the data file (`meta.whatsappNumber`, digits only, with country code). Leave empty to hide the button. |
| 4 | Brand look | Prompt 1 uses a neutral warm style with the trailing-dots mark as text. Swap in your real logo later. |

## What never goes on the page

Booking reference codes, passport or card details, exact addresses of private homes, phone numbers, relatives' names, live weather, road conditions, or anything else that changes minute to minute. Times come only from the trip file, with the status tag shown. Anything unconfirmed is labeled "to confirm."

---

## Part A: Build (run once, in order)

### Prompt 1: Build the dashboard with sample data

Paste into a new Lovable project.

```text
Build a mobile-first, read-only trip dashboard called "tagalong". One traveler, one trip. No backend, no database, no login, no analytics, no third-party scripts, no external fonts (use the system font stack), no map embeds, no API keys. Use the default React + TypeScript + Tailwind setup.

DATA: All content comes from one file, src/data/trip.json, imported statically. The components must never hard-code trip content. If a field is missing or empty, hide that section gracefully. Create src/data/trip.json with exactly this content:

{
  "meta": {
    "version": 1,
    "isSample": true,
    "traveler": "",
    "tripTitle": "San Francisco, Dec 7 to 9",
    "timezone": "America/Los_Angeles",
    "updatedAtLabel": "Sun Dec 6, 2:30 PM PT",
    "mode": "normal",
    "statusMessage": "",
    "whatsappNumber": ""
  },
  "flights": [
    { "id": "f1", "leg": "Outbound", "airline": "Sample Air", "flightNo": "SA 000", "from": "JFK", "to": "SFO",
      "departLocal": "2026-12-07T08:10", "departTz": "America/New_York",
      "arriveLocal": "2026-12-07T11:05", "arriveTz": "America/Los_Angeles",
      "status": "FROM_DOC", "note": "", "changed": null },
    { "id": "f2", "leg": "Return", "airline": "Sample Air", "flightNo": "SA 001", "from": "SFO", "to": "JFK",
      "departLocal": "2026-12-09T13:30", "departTz": "America/Los_Angeles",
      "arriveLocal": "2026-12-09T22:05", "arriveTz": "America/New_York",
      "status": "FROM_DOC", "note": "", "changed": null }
  ],
  "base": {
    "type": "FAMILY_HOME", "name": "Sample neighborhood, San Francisco area",
    "nights": "Mon Dec 7 to Wed Dec 9", "checkIn": "", "checkOut": "",
    "hostFirstName": "", "notes": "Area only. Exact address is not stored.", "status": "OPEN"
  },
  "transport": {
    "mode": "RIDES FROM FAMILY", "airportToBase": "Pickup at arrivals, about 30 min drive (to confirm)",
    "notes": "", "status": "OPEN"
  },
  "days": [
    { "date": "2026-12-07", "label": "Mon Dec 7", "theme": "Arrive and settle in",
      "items": [
        { "id": "d1a", "time": "11:05", "endTime": "", "title": "Land at SFO", "type": "anchor", "area": "San Francisco International Airport", "status": "FROM_DOC", "notes": "Sample item", "mapQuery": "San Francisco International Airport", "cancelled": false, "changed": null },
        { "id": "d1b", "time": "12:00", "endTime": "", "title": "Pickup and ride to base", "type": "planned", "area": "", "status": "OPEN", "notes": "", "mapQuery": "", "cancelled": false, "changed": null },
        { "id": "d1c", "time": "19:00", "endTime": "", "title": "Family dinner", "type": "protected", "area": "At base", "status": "OPEN", "notes": "Protected: nothing gets scheduled here", "mapQuery": "", "cancelled": false, "changed": null }
      ],
      "openWindows": [ { "from": "13:30", "to": "17:30" } ], "risks": ["Fog or rain can delay flights: check the airline app that morning"] },
    { "date": "2026-12-08", "label": "Tue Dec 8", "theme": "Open day", "items": [
        { "id": "d2a", "time": "10:00", "endTime": "12:00", "title": "Sample: brunch", "type": "planned", "area": "Sample area", "status": "ASSUMED", "notes": "", "mapQuery": "", "cancelled": false, "changed": null } ],
      "openWindows": [], "risks": [] },
    { "date": "2026-12-09", "label": "Wed Dec 9", "theme": "Head home", "items": [
        { "id": "d3a", "time": "10:30", "endTime": "", "title": "Leave for the airport", "type": "planned", "area": "", "status": "ASSUMED", "notes": "", "mapQuery": "", "cancelled": false, "changed": null },
        { "id": "d3b", "time": "13:30", "endTime": "", "title": "Flight home", "type": "anchor", "area": "SFO", "status": "FROM_DOC", "notes": "", "mapQuery": "", "cancelled": false, "changed": null } ],
      "openWindows": [], "risks": [] }
  ],
  "planB": { "active": false, "title": "", "summary": "", "options": [], "notes": "" },
  "openQuestions": [ { "id": "q1", "text": "Where will you be staying?", "priority": "must" } ],
  "changeLog": []
}

Field rules for the components:
- status is one of CONFIRMED, FROM_DOC, ASSUMED, OPEN. Show a small neutral "to confirm" chip on anything that is not CONFIRMED. CONFIRMED items get no chip.
- item type is one of anchor (fixed), planned, open, protected. Style anchors with a solid left bar, protected with a soft accent background and a small lock icon, planned plain, open dashed.
- changed is null or { "oldTime": "", "oldTitle": "", "reason": "" }. When present, show the old value struck through next to the new one, with the reason in small text. For flights, changed is null or { "oldDepartLocal": "", "oldArriveLocal": "", "reason": "" }.
- cancelled true: show the item struck through with a "cancelled" chip.
- planB.options is a list of { "rank": 1, "title": "", "whatYouDo": "", "when": "", "couldGoWrong": "", "verified": false }.

TIME RULES (important):
- Day items use "HH:MM" 24-hour in the trip timezone (America/Los_Angeles). Display as 12-hour with "PT" once per day header, for example "3:40 PM".
- Flights have local times plus an IANA zone for each end. Display each time at its own airport with the zone abbreviation, for example "8:10 AM ET" and "11:05 AM PT". Never convert silently.
- Use Intl.DateTimeFormat with the IANA zones. Do not add a date library.
- "Now" is computed in America/Los_Angeles.

LAYOUT (single scrolling page, max width 640px centered, big touch targets, works at 360px wide):
1. Header: text wordmark "tagalong" in lowercase with a trailing-dots mark (three small dots of decreasing size to its right), the trip title, and "Updated {meta.updatedAtLabel}" in small text. If meta.isSample is true, show a thin banner at the very top: "Sample data, not your trip".
2. Disruption banner: shown only when meta.mode === "disruption". Amber, full width, sticky under the header, showing meta.statusMessage. If planB.active is true, show a "See Plan B" button that scrolls to the Plan B card.
3. Plan B card: shown only when planB.active is true. Title, summary, then up to three option cards ranked 1 to 3. Each shows what you do, when, what could go wrong, and a "verified" or "not yet verified" chip. Notes at the bottom.
4. Right now card: before the trip starts, a countdown ("Trip starts in 4 days"). During the trip, the next upcoming item today with a live "in 2h 10m" and the time. After the trip, "Trip complete". If there is no next item, say so.
5. Flights card: each flight as a compact row with route, flight number, departure and arrival with zones, status chip, and note. Show changed values per the field rules.
6. Where you're staying + Getting around: two small cards from base and transport. Show only the fields that are filled in.
7. Days: horizontal day tabs (sticky). Default tab is today in America/Los_Angeles if within the trip, otherwise the first day. Each day shows its theme, a vertical timeline of items sorted by time, open windows as soft gaps ("Free: 1:30 PM to 5:30 PM"), and risks as small amber notes. Past items today are dimmed.
8. Open questions: list with a small "must" chip. Hide the card if empty.
9. Footer: if meta.whatsappNumber is non-empty, a "Message us on WhatsApp" button linking to https://wa.me/{number}. Below it: "Tagalong is a beta. Replies are drafted by AI and reviewed by a person."

STYLE: calm and warm. Off-white background, near-black text, one accent color (a deep teal), rounded cards, generous spacing, no gradients, no stock images. Support light and dark mode via prefers-color-scheme. Minimum text size 15px. Everything keyboard and screen-reader friendly, with real headings and sufficient contrast.

Do not add any feature not listed above.
```

### Prompt 2: Phone polish and edge cases

```text
Without changing the data schema or the content of src/data/trip.json, improve these things:
1. Test every section at 360px and 414px wide. Nothing may scroll sideways.
2. Day tabs: sticky, horizontally scrollable, current day pre-selected, large tap targets.
3. If a day has no items, show "Nothing planned yet" and any open windows.
4. If flights, base, transport, openQuestions or planB are empty, hide those sections with no empty frames.
5. Make the "Right now" card handle three states correctly: before the trip, during the trip (next item today, or "No more items today"), and after the trip.
6. Sort items by time within a day. Items with an empty time go at the end under "No time set".
7. Add a "Print or save as PDF" print stylesheet: single column, no sticky elements, no banners except the disruption banner.
8. Add visible focus styles and aria labels on the day tabs and the Plan B button.
Report what you changed in three lines. Do not add dependencies.
```

### Prompt 3: Privacy and publish check

```text
Harden the app for privacy without changing how it looks:
1. Add <meta name="robots" content="noindex, nofollow, noarchive"> to index.html and a public/robots.txt that disallows all crawling.
2. Set the page title to "tagalong" and remove any default branding, favicon text or description that names a person or place.
3. Confirm there are no analytics, tracking scripts, external fonts, external images, iframes or network requests other than loading the app itself. If you find any, remove them.
4. Confirm nothing writes to localStorage, cookies or a backend.
5. List every file that contains trip content. It should be src/data/trip.json only.
Report the findings as a short checklist.
```

**Publishing checklist (do by hand, in Lovable):**
1. Open the project's website-access setting before the first publish. Choose public or invite-only as decided above.
2. Publish. Open the live URL in a private browser window and on your phone.
3. If the publish settings let you edit the site name, make it unguessable (random characters, no names or places). This is not confirmed in the docs; if you cannot edit it, say so in the log and rely on neighborhood-level data.
4. Do not connect GitHub or any backend to this project.
5. Check: no "sample" banner after the real data swap, times show PT and ET labels, nothing sideways-scrolls on your phone.

---

## Part B: First real dashboard (after the traveler confirms the read-back)

### Prompt 4: Data swap (reuse this for every update)

Claude produces the JSON (Part D). Paste into Lovable:

```text
Replace the entire contents of src/data/trip.json with the JSON below, exactly as written. Do not modify any other file, component, style or dependency. If the JSON has a syntax error, tell me the line instead of fixing it yourself.

<paste JSON here>
```

Before publishing the update, check on your phone that the "Updated" label and the first day match the WhatsApp read-back he confirmed.

---

## Part C: Disruption changes (all use Prompt 4 with different data)

The disruption UI already exists from Prompt 1. For each case below, ask Claude (Part D) for a fresh JSON with the settings shown, then run Prompt 4.

| Situation | What Claude sets in the JSON | What the traveler sees |
|---|---|---|
| S2 watch, no action yet | Nothing changes. Do not update the page. | Nothing. |
| S3 flight delayed | `meta.mode` = "disruption"; `statusMessage` states the new time and what is not yet known; the flight gets `changed` with old and new times and `reason`; any ground leg that depends on it gets `changed` too; `meta.updatedAtLabel` refreshed | Amber banner, old time struck through, new time shown |
| S3 or S4 cancellation or missed connection | Same, plus `planB.active` = true with up to 3 ranked options, each with `verified` set honestly | Plan B card pinned under the banner |
| Plan chosen | Chosen option becomes the new flight or item with `status` CONFIRMED only after the traveler confirms in the chat; old values stay in `changed`; `planB.active` = false | Banner shows "Updated plan"; old plan struck through |
| Disruption over | `meta.mode` = "normal", `statusMessage` empty, `planB.active` false, `changed` values cleared | Back to normal view |
| New or moved item | Edit that item, set `changed` with `reason`, refresh `updatedAtLabel` | Old value struck through |
| The traveler cancels something | `cancelled` = true | Struck through with "cancelled" chip |

**Rule:** The WhatsApp message always goes first. The page is updated after the message is sent, and the message says "I've updated your page" only once that is true.

**Timing:** a data swap plus publish takes a few minutes. For S3 and S4, do not wait on the page. WhatsApp is the real-time channel, the page is the reference.

---

## Part D: Claude Project prompt for the JSON

Paste in the Project chat together with the current trip file. This is a standalone command, so it works without editing the system prompt.

```text
[DASHBOARD JSON]
Mode: normal | disruption
Reason for update (one line): <e.g. first real itinerary / flight delay / Plan B chosen / disruption over>

Using the current trip file, produce the complete contents of src/data/trip.json for the Tagalong dashboard, following the schema in the Lovable prompt set exactly (meta, flights, base, transport, days, planB, openQuestions, changeLog). Rules:
- Output only the JSON in one code block, then a short operator note outside it.
- meta.isSample = false. meta.updatedAtLabel = the current time written like "Sun Dec 6, 2:30 PM PT". meta.whatsappNumber = the digits I give you, or empty.
- Times: day items as "HH:MM" 24-hour in America/Los_Angeles. Flights as local time plus the IANA zone at each airport. If a time zone is unclear in the files, leave that item's status OPEN and list it in the operator note instead of guessing.
- Include status tags exactly as they are in the trip file. Do not promote any status.
- Never include booking reference codes, passport or card details, phone numbers, exact private addresses, relatives' names, weather or road conditions.
- For disruption mode: set meta.mode, statusMessage (plain, calm, says what is known and not known), the changed fields with old values and a reason, and planB with at most 3 ranked options. verified must be true only if the operator block of that Plan B message listed the fact as checked.
- Check before you answer: valid JSON, every date matches its day label, every time has the right zone, nothing in the JSON that is not in the trip file.
Operator note: list anything left out on privacy grounds, any item left OPEN, and what to verify on the page after publishing.
```

---

## Part E: End of trip

1. After the feedback message in WhatsApp, send Prompt 4 with `meta.mode` = "normal", all `changed` cleared, and a short `statusMessage` ("Trip complete. Thanks for testing."). Leave it up only if the traveler wants it.
2. When the traveler confirms, unpublish and delete the Lovable project. Project history and published versions hold his trip data until the project is deleted. Add it to the trip file's deletion checklist.

## Unverified items (check before relying on them)

- Whether the published URL name can be edited to something unguessable.
- Whether a free Lovable account is enough for a project you will edit several times a day during the trip; check your remaining credits first. If credits are tight, editing `src/data/trip.json` directly in Lovable's code view may avoid prompts; confirm it is available on your plan.
- Whether Lovable keeps any prior published version reachable by URL after an update.
