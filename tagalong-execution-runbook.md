# Tagalong execution runbook (v1, beta)

The traveler is in San Francisco Mon Dec 7 to Wed Dec 9, 2026 (confirm from his files). San Francisco is 3 hours behind New York: 9:00 AM PT = 12:00 PM ET.

Companion files: `tagalong-system-prompt.md`, `tagalong-intake-script.md` (message scripts S0 to S5, questions Q1 to Q10, branches), `tagalong-trip-file-template.md`, Tagalong Beta Log (sheet), `tagalong-lovable-prompts.md` (optional).

Menu names in WhatsApp differ by phone and version. If a name below does not match, look for the closest one.

---

## Part 1: Set up (about 90 minutes, do it tonight)

### 1.1 The phone and the number (20 min)
1. Confirm the eSIM line is active with data and can receive SMS. Test by texting it from another phone.
2. Check the plan stays active through at least Dec 10.
3. Install WhatsApp Business on this phone. Choose to register a different number, enter the new American number, and enter the SMS code.
4. Turn on two-step verification (Settings, Account). Save the PIN somewhere only you can reach.
5. Do not connect this number to any API or third-party tool before the trip. Keep it a plain Business app number so it stays your fallback.

### 1.2 Business profile (10 min)
Follow section 2 of the intake script:
- Name "Tagalong", trailing-dots logo, category Travel, description "Your texting travel co-pilot (beta)".
- Greeting message on. Away message off (keep the text for later).
- Create the five quick replies: `/hold`, `/gotit`, `/resend`, `/crop`, `/typeit`.
- Disappearing messages off.

### 1.3 Privacy settings on the Tagalong phone (5 min)
- Turn off media auto-download, or restrict it to Wi-Fi only.
- Turn off saving media to the photo gallery (iPhone: Save to Camera Roll off; Android: media visibility off).
- Chat backup: turn off, or note which cloud it uses so you can delete it later (deletion checklist).
- Notifications: sound on, lock-screen previews on, battery optimization off for WhatsApp Business (Android), and allow it through Do Not Disturb. Overnight S4 alerts depend on this.

### 1.4 Link your laptop (5 min)
- On the phone: Linked devices, Link a device. On the laptop open web.whatsapp.com (or the desktop app) and scan.
- This is where you read, copy text, download files and paste into Claude. Keep the phone on the same charger as the laptop.
- Create one folder on the laptop called `tagalong-trip` for downloads. Everything he sends that you must keep goes only there, and the deletion checklist covers it.

### 1.5 Claude side (15 min)
1. In the SIDEQUEST Project, start one new dedicated chat for the traveler. Name it "Tagalong: beta trip".
2. First message: paste everything between START and END in `tagalong-system-prompt.md`. (If you prefer Project custom instructions, paste it there instead, but that changes every chat in the Project.)
3. Check that web search is enabled for this chat. If it is off, every time-sensitive item will come back under VERIFY and you will check it by hand. Either way works, but you should know which.
4. Create the trip file: copy `tagalong-trip-file-template.md` into a new doc named `Trip file: [Traveler]`. Fill section 0 (Meta) now: consent on record will be filled once he agrees.
5. Each turn you paste three things: his message or file, the current trip file, and any operator note in [brackets]. When the chat gets very long or slow, open a new chat, paste the system prompt and the latest trip file, and carry on. The trip file is the memory, not the chat.
6. Keep an eye on usage. Max plan limits are weekly and shared across chats and Claude Code. Note your usage % in the Effort tab each night.

### 1.6 Logging sheet (5 min)
- Open the Tagalong Beta Log. In the Metric catalog tab, set the Keep? column. Suggestion: mark Core = Yes, Extra = No, Nice = Maybe for now. During the trip, log only what you marked Yes in real time.
- Plan for the Messages tab: do not enter timestamps by hand all trip. Each night use WhatsApp's Export chat (without media) and have Claude turn it into rows, then paste those in. Real-time effort goes to the Drafts tab (the four timestamps and the decision).

### 1.7 Dry run (30 min, required)
1. From a second phone, text the Tagalong number "hi" and run S1.
2. Send a made-up flight screenshot, a blurry one, and one with a fake card number. Check that `/resend`, `/crop` and the read-back all work.
3. Run the whole loop once and time it: message in, paste, draft back, edit, send. Your target is Claude draft in 60 seconds or less. Log it in the Drafts tab.
4. Test `[MAP]`, `[READBACK]`, `[WATCHLIST]`, `[DISRUPTION: flight delayed 90 minutes]` and `[MORNING BRIEF]` once each on the fake trip. Fix anything odd in the system prompt now.
5. Delete the fake data from the sheet (rows), the folder, the trip file and the phone.

**Go / no-go before you message the traveler:**
- [ ] The number receives and sends.
- [ ] Draft loop works in about a minute.
- [ ] Sensitive-screenshot handling tested.
- [ ] Trip file copy created.
- [ ] Phone charged, notifications loud.
- [ ] You have a second person with Project access who can cover if you are asleep or offline (see 3.3).

---

## Part 2: Onboard the traveler (Sun Dec 6 to his departure on Mon Dec 7)

The trip starts Mon Dec 7, so intake is compressed into hours, not days. Send the first message as soon as the dry run passes, at a time that is not too late for him (his location is unknown to us; ask if unsure). If he is already traveling when intake finishes, build the watchlist from his flights first and fill the rest in as he answers.

### Step 1. Pre-announcement (S0)
Send S0 from your normal number or chat, not the Tagalong number. It already says that replies are AI-drafted on Claude, reviewed by a person, and that the conversation is read. Wait for him to say yes or message "hi". That is your consent on record: write the date and how in section 0 of the trip file.

### Step 2. Welcome (S1)
When he messages the Tagalong number, send S1 (three bubbles) within a few minutes. Send one bubble at a time from the Business app.

### Step 3. Receive files (S2)
For every file or batch:
1. Acknowledge in one line (S2), using a quick reply for `/resend`, `/crop`, `/typeit`.
2. Download to `tagalong-trip` unless it is sensitive. If a card, passport or login is visible, do not download it. Send `/crop`.
3. Paste it into the Claude chat with the trip file and the note `[intake file]`.
4. Do not write a long reply. The acknowledgement is enough until he says done.

### Step 4. Map (S3, S4)
When he says *done*, or about 10 minutes of silence follow his last file, send S3. Then paste `[MAP]` with the trip file. Check every time and zone against the original files before you send anything. Then log the extraction in the Intake tab (fields extracted, correct, wrong, missing, minutes to map).

### Step 5. What I see so far (S5), then questions
Send S5 with the first gap question. Ask one question at a time, in priority order, skipping what the files answer (Q1 to Q10 and branches B1 to B3 in the script). Accept "skip" and "not sure yet": mark OPEN and move on. Log each question in the Questions tab (asked time, answered time, answer type).

Likely path: family visit, no hotel, no car. Use the combined case: Q1, B1a, B2 (rides from family), B3, then Q6 to Q10. Collect first names or roles and neighborhood only, never exact addresses.

### Step 6. Read-back and confirmation
Once Q1 to Q4 and Q9 are answered, run `[READBACK]`. Send one message per day in the script's format. Ask him to reply ✅ or fix. After he confirms, set those items to CONFIRMED in the trip file and log confirm and fix counts in the Itinerary tab.

### Step 7. Close intake (section 7 of the script)
Send the closing message. Then run `[WATCHLIST]` and `[AUDIT]` and store the results in section 5 of the trip file. Set his morning brief time and quiet hours in section 0. Confirm he said yes to flight watching (Q10).

### Step 8. Build the Plan B pack (before his first flight on Mon Dec 7)
For each flight, have Claude write the pack from the playbook: 2 or 3 same-day alternates, ground options, a late-night food option near the base, who to notify. Save it in section 6 of the trip file. You should be able to answer "what's the first thing I'd tell him" for each scenario before anything goes wrong.

### Step 9. Optional dashboard
Only if he agrees to a link. Follow `tagalong-lovable-prompts.md`: build it with sample data first, swap in real data after he confirms the read-back. If you skip it, nothing else depends on it.

### Intake milestones
| By | Done when |
|---|---|
| Sun Dec 6 (today) | Number live, dry run done, S0 sent, files coming in |
| Before his first flight on Mon Dec 7 | Files mapped, flight anchors CONFIRMED, watchlist built, consent for flight alerts, brief time set |
| During the trip | Rest of the read-back, open questions and Plan B pack, in that order |

If he goes quiet at any step: wait, then send one gentle nudge the next morning. Never two.

---

## Part 3: During the trip (Mon Dec 7 to Wed Dec 9)

### 3.1 Coverage: be honest with yourself and with him
You cannot be at your best for 24/7. Do this instead:
- Ask him his quiet hours (Q9) and respect them for everything except S4. His awake hours in PT: roughly 7 AM to 11 PM PT = 10 AM to 2 AM ET.
- Do not promise response times. The system prompt already says the team replies as soon as it can.
- Overnight, only three things should wake you: a flight change on his watchlist (S3 or S4), an emergency message from him, or a ground-leg failure on arrival or departure day.
- Arrival day (Mon Dec 7) and departure day (Wed Dec 9) are the high-risk days. Be fully available and awake from three hours before each flight until he is at his base or home.
- Set a phone alarm for each watchlist check time (below). Do not rely on remembering.
- Ask a second person with Project access to be a backup, and tell the traveler "a teammate may cover some hours", since consent covers the team reading it. Give them this runbook, the system prompt and the trip file.

### 3.2 Watchlist schedule (set alarms from the confirmed times)
Using each flight's scheduled departure time, T:
| Check | When | What to look at |
|---|---|---|
| 1 | T minus 72 hours | Flight exists and matches the file; the weather outlook for San Francisco and any connection airport |
| 2 | T minus 24 hours | Status, gate, equipment, inbound aircraft's earlier leg, forecast |
| 3 | T minus 6 hours | Same, plus pickup and ground legs |
| 4 | Every 30 minutes from T minus 3 hours until boarding | Status and gate only |
| 5 | Landing | Landing time against the pickup time |

Where to check (each is a VERIFY item, never memory): the airline's page or app; the airport's status page; a flight tracker (FlightAware is one) for the inbound aircraft; the NWS forecast; Caltrans road conditions before any long drive. Claude's `[WATCHLIST]` output lists the exact rows for his flights.

Escalation (from the template): a delay of 30 minutes or more, a gate or equipment change, a connection buffer under 60 minutes, or a severe weather warning.

### 3.3 The daily rhythm (all in San Francisco time unless marked)
| When | What you do |
|---|---|
| Night before | Run `[AUDIT]` on tomorrow. Check tomorrow's anchors and the forecast. Update the trip file. |
| At his brief time | Run `[MORNING BRIEF]`, check each item under VERIFY, send. The brief has today's anchors with times and zones, one timing risk, one suggestion if there is open time, and "reply *plan* anytime." |
| During the day | Reply to his messages with the loop below. Do not message him unprompted, except for a change that affects a plan (S3 or S4). |
| Evening | Optionally one short check-in only if he has gone quiet and something was planned. |
| Before you sleep (10 min) | Export the chat (no media) and turn it into Messages rows. Fill the Daily and Effort tabs. Record your Claude usage %. Fix the trip file's change log. |

### 3.4 The reply loop (target: draft in 60 s, total under about 5 min when awake)
1. Read his message. Download any file to the folder (skip sensitive images).
2. Paste: his message, the current trip file, and an optional note. Do not paste the whole chat history.
3. Claude returns DRAFT and OPERATOR. Read OPERATOR first: confidence, VERIFY list, flags.
4. Do every VERIFY item or rewrite that line as a hedge. Never send a draft with an open VERIFY.
5. Edit the draft: shorter is better, and it should sound like a text. Send each bubble separately.
6. Apply TRIP FILE UPDATES. Log the draft: four timestamps, your decision (approved as-is, light edit, heavy edit, rewritten, discarded, manual only), edit reason, VERIFY outcome.
7. If the draft was wrong, log what kind of wrong it was. That is your accuracy data for the capstone.

Quality rules while you review: every fact has a source; every time has a zone; one question at a time during intake; recommendations are one best plus one backup; family time and anything he marked fixed is protected; you never promise a booking, refund or outcome.

### 3.5 Recommendations
- Let him ask, or answer inside an open window. Do not push suggestions into protected time.
- Confirm hours and prices before sending; hedge if you cannot ("usually", "worth checking").
- Without a car, sort by walking or rideshare distance from where he is; if you do not know where he is, ask.
- Day one: layers and comfortable shoes for hills are sensible general tips for San Francisco in December. Do not give medical advice.
- Log each recommendation (type, whether it was verified before sending, accepted, followed, rating).

### 3.6 Disruption protocol (when a watchlist trigger hits or he reports a problem)
Timeline to aim for. Times are from the moment you notice:
| Minutes | Action |
|---|---|
| 0 to 2 | Classify: S2 watch, S3 act, S4 urgent. Write the time you noticed it in the Disruptions tab. |
| 2 to 3 | Paste `[DISRUPTION: what happened, which flight, what he has said]` and the trip file. |
| 3 to 5 | Send the first bubble: one line of acknowledgement and the single most useful action now (for example, open the airline app and look at rebooking, or "don't leave the gate area yet"). Do this before you have the options. |
| 5 to 15 | Verify the options (airline rebooking, alternates, airport status). Send up to three options, ranked by speed and reliability, each with what he does, when, what could go wrong, and whether it is verified. |
| After | Update the trip file: affected items CHANGED with old and new values; refresh the watchlist; record the event. If a dashboard exists, update it after the message, not before. |

Rules: do not promise rebooking, compensation or refunds; costs are unknown until verified; no emoji; calm and specific. For an emergency, the first line is "If you're in danger or need urgent medical help, call 911 now."

Quick scenario starters (full playbook in section 6 of the trip file):
- Delay under 60 minutes: tell him only if it affects pickup or a booked item.
- Delay of 60 to 180 minutes: tell him now, ask him to look at rebooking in the airline app, notify his pickup person through him.
- Cancellation: he calls and uses the app at the same time (queues move fast); you pull alternates.
- Missed connection: "Don't leave the gate area yet. Check the app for a rebooking."
- Fog, storm or ground stop: say what is known and not known; offer a hotel near the airport; do not guess closure status.
- Road closure: offer to move the plan to another day; never encourage unsafe driving in bad weather.
- Lost bag: file with the airline before leaving the airport.

Run one drill before his first flight on his real flights ("what if SA 123 is delayed 2 hours?") and log it as a simulated event.

### 3.7 Things that go wrong with the operation itself
| Problem | Do this |
|---|---|
| Phone dead or offline | Linked devices may keep working for a while, but do not rely on that. Plug in, reconnect, and tell him by whatever channel you have. |
| Claude slow, down or at its limit | Fall back to the trip file and the playbook yourself. Send a manual reply. Mark "Manual only" in the Drafts tab. |
| You cannot verify something | Say so in the message and give him the next best step. |
| He sends something sensitive | `/crop`. Do not download or store. |
| He asks to stop or delete | Confirm in one line, pause, follow the deletion checklist. |
| He asks if you are a person | The answer from the script: "I'm an AI (Claude). A teammate reviews every reply before it goes out." |
| You are unsure whether something is safe | Do not send it. Hold with `/hold`, check, then reply. |

### 3.8 What to capture for the capstone
- Every draft: the four timestamps, decision, confidence number, whether the outcome was correct. The Summary tab computes median draft time, accuracy, and accuracy at 95% confidence or higher against your targets (60 s, 98%, 95%).
- Retention: whether he messages again in the 6 to 48 hours after first contact. The sheet computes it from the Messages tab.
- Feedback in his own words (quotes). Ask three things at the end: rating, would you use it again, would you pay. Do not push for a number mid-trip.
- Your own effort: minutes per day, Claude usage %. This is your unit-economics evidence.

---

## Part 4: End of trip (Wed Dec 9 to Fri Dec 11)

1. After he lands home, run `[END OF TRIP]`. Send the wrap-up, the feedback request and the deletion reminder.
2. Complete the Feedback tab the same day.
3. Pick which metrics to keep (Keep? column), then archive the sheet as it stands.
4. Run the deletion checklist in the trip file section 10:
   - [ ] WhatsApp media on the Tagalong phone
   - [ ] Downloads on the laptop (`tagalong-trip` folder, WhatsApp Web downloads)
   - [ ] WhatsApp cloud backup
   - [ ] Attachments in the Claude chat
   - [ ] The trip file, or an anonymized version if he agrees
   - [ ] The log sheet's identifying data (names, areas, times) unless he agrees to keep it anonymized
   - [ ] Lovable project, if you built one
   - [ ] A confirmation message to him once done
5. Note the date you finished deleting.

---

## One-page cheat sheet (keep it open during the trip)
- Open VERIFY items = do not send.
- Time + zone on everything. Never convert silently.
- One question at a time. One best option + one backup.
- Family time is protected.
- Disruption: first bubble in 5 minutes with one action; options within 15.
- Never promise rebooking, refunds or response times.
- Sensitive screenshot: `/crop`, do not download.
- After each exchange: trip file, then the draft log.
- Nightly: export chat, fill Daily and Effort, note Claude usage %.
