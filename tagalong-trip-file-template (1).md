# Trip file: [Traveler] / San Francisco / Dec 7-9, 2026 (TEMPLATE v1)

Backend only. The traveler never sees this file. Copy the template into a new doc, fill it as files and answers arrive, and paste the current version into the Project chat each turn.

**Rules**
- Status tags on every fact: CONFIRMED (he said it or confirmed it) / FROM_DOC (read from a file, not yet confirmed) / ASSUMED (never state as fact) / OPEN (unknown).
- Times: always local time plus zone (PT or ET). Dates written as "Mon Dec 7".
- Never store: passport, card or loyalty details, passwords, full booking reference codes, exact addresses of private homes. Point to the WhatsApp message instead ("WhatsApp, Dec 3, 4:12 PM ET").

---

## 0. Meta
| Field | Value |
|---|---|
| File version | v[ ] |
| Last updated (ET / PT) | |
| Trip status | INTAKE / READY / LIVE / DISRUPTION / CLOSED |
| Consent on record | AI-drafted replies reviewed by team: [date, how]. Conversation read by team: [date]. Proactive flight alerts: [yes/no, date]. |
| Operator hours | [e.g. aiming for 24/7; no promised response time] |
| Morning brief time (PT) | [ ] |
| Quiet hours (PT) | [ ] |

## 1. Traveler profile
| Field | Value | Status |
|---|---|---|
| Name (first name only) | | |
| Traveling with | | |
| Flying from | | |
| Purpose of trip | | |
| Interests | | |
| Pace (packed / balanced / relaxed) | | |
| Food restrictions and must-haves | | |
| Mobility, hills, weather notes | | |
| Budget vibe (budget / mid / splurge) | | |
| Driving comfort (hills, long drives, if driving) | | |
| Languages / tone preference | | |

## 2. Anchors (hard facts)
### 2a. Flights
| Leg | Airline + flight no. | Date | Departs (airport, local time + zone) | Arrives (airport, local time + zone) | Connection? (airport, buffer) | Source | Status |
|---|---|---|---|---|---|---|---|
| Outbound | | | | | | | |
| Return | | | | | | | |

### 2b. Lodging / home base
| Field | Value | Status |
|---|---|---|
| Base type | HOTEL / RENTAL / FAMILY_HOME / FRIENDS / UNBOOKED / OTHER | |
| Name or area (area only for private homes) | | |
| Nights (from, to) | | |
| Check-in / check-out time | | |
| Host contact (first name or role only) | | |
| Distance and time from airport | | |
| House routines or constraints | | |
| Exact address | NOT COLLECTED for private homes | |
| Source | | |

### 2c. Transport
| Field | Value | Status |
|---|---|---|
| Mode in San Francisco | OWN CAR / RENTAL / RIDES FROM [role] / RIDESHARE / TRANSIT / WALKING | |
| Airport to base plan (who, when, how) | | |
| Rental (company, pickup place and time, return) | | |
| Buffer rule for timed plans | +15 to 20 min | |
| Long drives or day trips planned (Napa, Tahoe, the coast) | | |

### 2d. Reservations, tickets, fixed events
| Item | Date | Time + zone | Place (area) | Who | Protected? (Y/N) | Source | Status |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## 3. Day-by-day
Repeat for each day. Tag every item.
### Mon Dec 7
| Time (PT) | Item | Type (anchor / planned / open) | Where (area) | Source | Status | Notes (buffers, verify) |
|---|---|---|---|---|---|---|
| | | | | | | |
**Open windows:** [from, to]
**Risks to watch:** [e.g. tight pickup, fog delays, late arrival]

(Tue Dec 8, Wed Dec 9: same table.)

## 4. Open questions
| ID | Question | Priority (must / should / nice) | Asked at | Answered at | Answer | Moved to |
|---|---|---|---|---|---|---|
| | | | | | | |

## 5. Flight and route watchlist
**How Claude builds it ([WATCHLIST]):** for each flight leg and each ground leg that depends on it, fill one row. Track:
1. The flight itself (status, gate, equipment change).
2. The inbound aircraft's previous leg, where the airline shows it. A late inbound plane is the most common cause of a delay.
3. Departure and arrival airport conditions and weather, including the weather outlook (fog, wind, rain) for San Francisco and any connection airport.
4. Backups: the next 2 or 3 same-day flights on the same route (same airline first, then partners), with times, so Plan B is ready before it is needed.
5. Connection buffer against the airline's minimum connection time.
6. The ground legs tied to the flight: pickup time, rental counter closing time, check-in cutoff, any dinner or event.

| Item | Date | Scheduled (local + zone) | What to track | Check times (PT) | Escalate if | Where to check (VERIFY) | Last check | Status |
|---|---|---|---|---|---|---|---|---|
| Outbound flight | | | flight, inbound plane, SFO conditions | T-72h, T-24h, T-6h, then every 30 min from T-3h to boarding | delay of 30+ min, gate or equipment change, buffer under 60 min, severe weather warning | airline app/page, airport page, a flight tracker | | |
| Return flight | | | same | same | same | | | |
| Pickup / ground leg | | | pickup time vs. landing | landing time | landing delayed by 30+ min | message host | | |
| Road conditions (if a long drive) | | | closures, traffic, chain rules if mountains | morning of, and 2 h before leaving | any closure or advisory | Caltrans road conditions | | |

Severity ladder: S1 info (no action), S2 watch (message him only if it affects a plan), S3 act (message him now with options), S4 urgent (safety, stranded, or less than 2 hours to act).

## 6. Disruption playbook
Targets (proposed, adjust): Claude drafts within 60 seconds. Operator sends within 5 minutes for S3 and S4, 15 minutes otherwise.

| Scenario | Trigger | First 5 minutes | Prepare in advance | Verify | Message starter |
|---|---|---|---|---|---|
| Delay under 60 min | Status shows delay | Check whether any ground leg or connection is affected | Pickup person's number (host to message) | Airline status, inbound plane | "Your flight is running about [X] min late. I'll tell you if that changes anything on your end." |
| Delay 60-180 min | Delay at or above 60 min | Check connection risk, notify pickup, ask him to open the airline app and look at rebooking options | Same-day alternatives, rental counter hours, late check-in | Airline policy on rebooking, rental hold times | "Your flight is now delayed to [time PT]. First, open the airline app and check rebooking options. I'm pulling alternatives now." |
| Cancellation | Status shows cancelled | He contacts the airline in the app and by phone at the same time (queues move fast); you pull alternatives | 2 or 3 backup flights, hotel options near the airport, ground transport | Airline rebooking and refund policy, current US rules | "Your flight was cancelled. Do this now: open the airline app and look for rebooking. I'll find the best alternatives and send them in a few minutes." |
| Missed connection | He reports landing late or gate closed | Check the app for automatic rebooking before he leaves the gate area; find next flight | Connection airport options | Airline rebooking status | "Don't leave the gate area yet. Check the app for a new booking. Tell me what it says." |
| Ground stop / diversion / severe weather | Airport or flight status | Check the airport status page; tell him what is and is not known | Hotel near the airport, weather plan | Airport status, airline advisories | "San Francisco is [status]. Here's what we know and don't." |
| Road closure | Closure on his route | Offer alternate route or delay | Alternate route, timing | Caltrans road conditions | "The road to [place] shows [status]. Want to move this to [day]?" |
| Lost or delayed bag | Bag not on belt | File a report with the airline before leaving the airport | Essentials list, nearby stores | Airline baggage policy | "File a report at the airline's baggage desk before you leave the airport. Keep your bag tag." |
| Lodging or host problem | No access, host unavailable | Call the host or property; find a backup | 2 backup options near the base | Availability and price | "Let's get you a place to go tonight. Where are you right now?" |
| Rental or ride fails | No car, no ride | Rideshare or transit backup | Backup ride plan | Fare ranges | "Plan B: [option]. Estimated [time]." |
| Illness or injury | He reports it | 911 line first, then supportive message | Nearest urgent care and hospital (VERIFY) | Location, hours | "If you're in danger or need urgent medical help, call 911 now." |
| Lost wallet, phone or ID | He reports it | Tell him to contact his bank and carrier; no sensitive details in chat | Steps for replacing | | "First, call your bank to freeze the card. Do you still have access to your flights?" |

### Plan B pack (build before the trip, per flight)
- 2 or 3 alternate same-day flights with times.
- Ground options from the airport to the base (host, rideshare, transit), with rough time.
- One late-night food option near the base for a late arrival (VERIFY hours).
- Who to notify if plans change (first name or role only), and how.

## 7. Preferences learned
(Add as they appear: places liked or disliked, pace feedback, messages he found useful or annoying.)

## 8. Change log
| Time (ET) | Item | Old | New | Reason | Source |
|---|---|---|---|---|---|
| | | | | | |

## 9. Source index
| Date and time received (ET) | Type | Pointer (WhatsApp message) | Read OK? | Deleted on |
|---|---|---|---|---|
| | | | | |

## 10. Deletion checklist (after the trip)
- [ ] WhatsApp media on the Tagalong phone
- [ ] WhatsApp Web / Desktop downloads folder on the linked laptop
- [ ] WhatsApp cloud backup (iCloud or Google Drive) deleted or turned off
- [ ] Attachments uploaded to the Claude Project or chats
- [ ] This trip file, or a decision to keep an anonymized version
- [ ] Logging sheet: keep anonymized behavior data only if the traveler agrees; remove names, areas and times that identify him
- [ ] Confirmation sent to the traveler when done
