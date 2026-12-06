# Tagalong intake script (v1, beta)

Everything the traveler sees is a WhatsApp message. Text in quotes is ready to send; replace [brackets] and check anything marked VERIFY before sending. Claude drafts each reply from the system prompt, and the operator reviews it.

## 0. The loop for every message (operator)
1. The traveler sends a message or file. Download any attachment from WhatsApp Web or Desktop (linked device).
2. Paste his message, the attachment, and the current trip file into the Project chat.
3. Claude returns DRAFT and OPERATOR blocks.
4. Check everything under VERIFY BEFORE SENDING. Edit the draft.
5. Send from the Business app. Update the trip file with the TRIP FILE UPDATES lines. Add a row to the log.
6. Do not copy sensitive screenshots (passport, card, logins) anywhere. Do not download them. Ask him to resend a cropped version.

## 1. The next six hours
| When | What |
|---|---|
| 0:00 to 0:45 | Business app set up (section 2). System prompt pasted into the Project. Blank trip file created from the template. |
| 0:45 to 1:15 | Dry run: text the Tagalong number from a second phone with a fake flight screenshot. Run steps S1 to S5 once and time the loop. |
| 1:15 | Send S0 (the pre-announcement) to the traveler from your normal number or chat. |
| 1:15 onward | He sends files. Run S2 to S5 as they arrive. Start the question bank once he says "done" or goes quiet for about 10 minutes. |
| Before his first flight on Mon Dec 7 | Intake complete: every anchor CONFIRMED, read-back sent and confirmed, watchlist built. |

## 2. Business app setup
- Profile: name "Tagalong", the trailing-dots logo, category Travel, short description "Your texting travel co-pilot (beta)".
- Greeting message: "Hi, this is Tagalong, a texting travel co-pilot in beta. Say hi to get started."
- Away message (off): leave off so it does not trigger mid-conversation. Keep this text ready: "Thanks for messaging Tagalong. A teammate reviews every reply, so it may take a few minutes. If this is an emergency, call 911."
- Quick replies (type / to use):
  - /hold: "Checking on that, back in a few minutes."
  - /gotit: "Got it, thanks."
  - /resend: "I can't read that one clearly. Could you resend it as a screenshot or PDF?"
  - /crop: "Thanks. That one shows a [passport / card] number. I won't use it. Could you resend it cropped so only the booking details show?"
  - /typeit: "I can't use voice notes. Could you type that, or send a screenshot?"
- Turn WhatsApp disappearing messages off. Turn off automatic media backup to cloud if you can, or note it for the deletion checklist.

## 3. Message scripts

### S0. Pre-announcement (send to the traveler now)
"Hi [Name], Tagalong is ready for you. Save this number as 'Tagalong' and message 'hi' whenever you're ready. Then send us every booking you have for San Francisco (screenshots and PDFs are fine) and we'll build your itinerary from there. As agreed, replies are AI-drafted on Claude and reviewed by our team, and we read the conversation. Please crop out passport and card numbers first."

### S1. Welcome (after his first message)
Bubble 1: "Hi [Name], this is Tagalong, your texting travel co-pilot for San Francisco. Quick heads-up: I'm an AI (Claude), and a teammate reads and reviews every reply before it goes out, so answers may take a few minutes."
Bubble 2: "Let's start with what you already have. Send me everything for the trip: flight confirmations, hotel or Airbnb bookings, rental car, tickets, reservations. Screenshots, PDFs and forwarded emails all work, in any order and in as many messages as you like."
Bubble 3: "Please crop out passport numbers, card numbers and logins first. When you've sent it all, reply *done*. If nothing is booked yet, reply *nothing yet* and we'll build it from scratch."

### S2. Acknowledgments (one line per file or batch)
- Single file: "Got it: your [flight / hotel / car / ticket]."
- Several at once: "Got [N] so far ([2 flights, 1 hotel]). Keep them coming, or reply *done*."
- Unreadable: use /resend.
- Sensitive: use /crop.
- Voice note: use /typeit.

### S3. When he says done (or about 10 minutes of silence after files)
"Thanks, that's a good start. Give me a few minutes to map it out."
If he is silent and you have files, map anyway. If he sent nothing, send once: "No rush. Whenever you're ready, send what you have, or reply *nothing yet* and I'll ask a few questions instead."

### S4. Mapping (operator)
Run [MAP] in the Project chat. Claude returns the updated trip file, the gap list in priority order, and the first question. Check every extracted time and time zone against the original file before sending anything.

### S5. What I see so far
"Here's what I see so far:
- Mon Dec 7: [flight, route, landing time PT]
- [Lodging line, or "No place to stay in your files yet"]
- Wed Dec 9: [return flight, departure time PT]
A few quick questions to fill the gaps. First: [Q-next]"
Rules: anchors only. No recommendations yet. If something looks inconsistent, ask about it first.

## 4. Question bank
Ask one at a time, in this order. Skip any question his files already answer. Accept "skip" or "not sure yet": mark the item OPEN and move on. Do not ask more than about 10 questions in total. If he does not answer within about 30 minutes, wait. Send at most one gentle nudge the next morning.

| ID | Priority | Ask | Fills |
|---|---|---|---|
| Q1 | Must | Arrival and departure: "What day and time do you land in San Francisco, and where are you flying from?" then "And when do you fly out?" | Flights, origin |
| Q2 | Must | Where he sleeps: "Where will you be staying in San Francisco?" (hotel or Airbnb, with family or friends, not sure yet) | Base. Branch B1 |
| Q3 | Must | Getting around: "How will you get around: your own car, a rental, rides from someone, or rideshare and transit?" | Transport. Branch B2 |
| Q4 | Must | Purpose and fixed plans: "What's the main reason for the trip, and is anything already set? Dinners, meetings, events?" | Anchors. Branch B3 |
| Q5 | Should | "Are you traveling alone, or is anyone with you?" (skip if family visit already covered it) | Party |
| Q6 | Should | "What do you like doing on trips? Food, hikes, museums, sports, live music, shopping, nothing in particular?" then "Packed days, balanced, or relaxed?" | Interests, pace |
| Q7 | Should | "Any food restrictions or must-haves? Anything about walking, hills or weather I should plan around?" | Constraints |
| Q8 | Should | "Rough budget vibe for meals and activities: budget, mid-range, or splurge?" | Budget |
| Q9 | Must | "What time should I send your morning plan (San Francisco time)? And any hours I shouldn't message you?" | Brief time, quiet hours |
| Q10 | Must | "Want me to watch your flights and message you if anything changes?" | Consent for proactive alerts |

## 5. Branches

### B1. No lodging reservation
Trigger: at Q2 he says family, friends, not sure yet, or there is no lodging file.

**B1a. Family or friends**
1. "Nice. Which nights will you be there, and what neighborhood or nearest main cross-street? Just the area is fine, no exact address needed."
2. "Roughly how far is that from the airport? Are they picking you up?" (If he does not know, mark OPEN and ask the host later.)
3. "Any house routines I should plan around, like dinner times or early nights?"
Trip file: Base type FAMILY_HOME. Area only. Exact address: NOT COLLECTED. Source: his words.

**B1b. Not booked yet**
1. "Want help choosing a base? Tell me which areas you're considering, or what you'd like to be near, and your budget per night."
2. Draft 2 or 3 neighborhood options with a one-line trade-off each (VERIFY prices, distance from the airport, and current availability). "I can't book it for you, but I'll compare and tell you what to look for."
Trip file: Base type UNBOOKED. Mark every lodging-dependent item ASSUMED until he chooses.

**B1c. Staying outside San Francisco (Oakland, Marin, the Peninsula, wine country)**
Ask the base area and nights. Treat drive times, bridge and highway traffic, and weather as VERIFY items. Add a watchlist line for road conditions.

**B1d. No overnight (day trip or red-eye)**
Ask where he leaves bags and how he spends the gap between landing and leaving. Skip lodging-dependent questions.

### B2. No car
Trigger: at Q3 he says no car, rides, rideshare, or transit.

- Rides from someone: "Who's driving, and are they free for pickup on [date] at [time] PT?" Then plan activities within a short ride of the base.
- Rideshare or taxi: "Got it. I'll build in travel time and tell you when to book a ride for anything with a set time. Do you want rides suggested, or will you handle them?" (VERIFY typical fare ranges and airport pickup rules before quoting.)
- Transit or walking: "San Francisco has BART (which serves the airport) and Muni (VERIFY current routes, schedules and fares). Roughly where is your base relative to a stop?"
- Rental later: "Which day and location will you pick it up, and for how long?"
- Always: add 15 to 20 minutes of buffer to timed plans. If anyone drives him on a long trip (Napa, Tahoe, the coast): "Road and weather conditions can change quickly. I'll check official closures before any long drive." (VERIFY via Caltrans road conditions and the National Weather Service.)
Trip file: Transport mode, who drives, pickup arrangements, buffer rule.

### B3. Family visit
Trigger: at Q4 he says he is visiting family or friends.

1. "Who are you visiting, and for how many days? A first name or 'my sister' is fine."
2. "What's already planned with them? Meals, events, anything with a time. I'll treat those as fixed."
3. "How do you want your time split: mostly with family, balanced, or mostly on your own?"
4. "Should I suggest things you can do together, or just things for you? Anyone with mobility, dietary or early-bedtime needs I should plan around?"
5. Optional: "Any gifts, groceries or errands to fit in?"
Rules: Family time is PROTECTED. Never schedule or suggest over it. Offer open windows instead ("You're free Tue 10 AM to 3 PM PT"). Collect first names or roles only. Do not ask for addresses.

### Combined case (family visit, no lodging booking, no car)
This is the most likely combination. Order: Q1, B1a, B2 (rides from family), B3, then Q6 to Q10. The itinerary becomes: flights and pickup times as anchors, family events as protected blocks, and open windows with suggestions for the free time.

## 6. Read-back and confirmation
Send once Q1 to Q4 and Q9 are answered. One message per day, in this format:

"*Mon Dec 7*
- 10:15 AM PT: Land at SFO (flight [number]) _from your file_
- 12:00 PM PT: [Pickup / ride to base] _from you_
- 6:30 PM PT: [Family dinner] _from you_
_Open: nothing planned after 9 PM_"

Rules: label each item with where it came from. Mark unconfirmed items "please confirm". Then: "Reply ✅ if this all looks right, or tell me what to fix." Anything he does not answer stays FROM_DOC and is flagged again in the morning brief. After he confirms, move items to CONFIRMED and log the confirm and fix counts.

## 7. Closing intake
"You're set. How to use me: text anything, anytime, and send photos or screenshots of anything new. Type *plan* for today's plan. I'll send your morning plan at [time] PT and keep an eye on your flights. If something changes, I'll message you first. To pause me, type *stop*."
Operator: run [WATCHLIST] and [AUDIT] now and store the results in the trip file.

## 8. Edge cases
| Situation | What to do |
|---|---|
| "Nothing yet" or no files | Skip to the question bank. Ask Q1, Q2, Q3, Q4 first. |
| Only a flight | Build a skeleton: arrival, departure, open days. Ask Q2 and Q3 next. |
| Blurry or cropped file | Read what is legible, list what is not, use /resend. |
| Two files disagree (different dates or times) | Do not choose. Ask: "Your hotel says [X] but your flight says [Y]. Which is right?" |
| Date looks ambiguous (05/12) | Ask which format. Never guess. |
| Time zone not stated | Ask. Never convert silently. |
| Voice note | Use /typeit. |
| Link instead of a file | Ask for a screenshot or pasted text. |
| Sensitive screenshot | Use /crop. Do not download or store it. |
| Long forwarded email thread | Extract only booking details. Do not copy personal chatter. |
| Group chat screenshot | Extract only trip facts. Do not repeat other people's messages. |
| He changes plans mid-intake | Update the file, note it in the change log, re-ask only what changed. |
| "Surprise me" | Offer two short plan options and ask which he prefers. |
| He goes silent | Wait. One gentle nudge the next morning. Never more. |
| "Are you a person?" | "I'm an AI (Claude). A teammate reviews every reply before it goes out." |
| He asks to delete his data or stop | Confirm in one line. Pause. Flag the operator to follow the deletion checklist. |
| Past-dated or other-city booking | Ask whether it belongs to this trip. |
| Multi-city or day trips (Oakland, Napa, Tahoe) | Treat as a separate leg with its own base and travel time. VERIFY road and weather conditions. |

## 9. Operator rules
- Never promise a response time. The team replies as soon as it can.
- Never send a draft with an unresolved VERIFY item. If you cannot verify, rewrite it as a hedge or hold it.
- Log every message, decision and edit as you go (see the logging sheet).
- If the traveler reports an emergency, send the 911 line first, then everything else.
