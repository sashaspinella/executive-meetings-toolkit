# Executive Meetings Toolkit

**How to run 3–4 executive meeting rooms at a major conference without the master schedule falling apart.**

At large veterinary industry conferences (VMX and WVC), I managed all of the top-to-top executive meetings with customers and clients. That meant 3–4 on-site meeting rooms, dozens of executives and a master schedule that changed by the hour. I replaced the back-and-forth email scheduling with an automated self-serve system I built in Calendly.

This toolkit is a generic, reusable version of that system and its supporting templates. No company-confidential material is included.

---

## The problem

- Executives, account teams and customers all trying to book the same few rooms and the same few leaders
- Double-bookings, no-shows and room changes discovered on-site
- One person holding the master schedule in their head

## The system

```text
 Account team requests  →  Calendly booking page (per room / per exec)
                                    │
                                    ▼
                         Rules enforced automatically:
                         • room capacity and buffers
                         • exec availability windows
                         • required intake questions
                                    │
                                    ▼
                         Master schedule (single source of truth)
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
              Exec briefing    Room run sheet   Daily changes
              cards            for on-site      digest
```

## Setup guide

1. **One event type per room** (Room A, Room B…) so room capacity can never be double-booked
2. **Executive availability** set as a layered calendar, so a leader can't be in two rooms at once
3. **Buffers** of 10–15 minutes between meetings for room reset and executive transit
4. **Required intake questions:** customer, attendees, account owner, objective, sensitive topics
5. **Confirmation and reminder emails** with the room location and on-site contact
6. **A master schedule view** exported daily and shared with executives and room hosts

## Templates

### Executive briefing card (one per meeting)

```text
MEETING:      [Customer] × [Executive]       ROOM: [ ]   TIME: [ ]
ATTENDEES:    [Name, title] ...
ACCOUNT LEAD: [Name, mobile]
OBJECTIVE:    [One sentence]
CONTEXT:      [Relationship status, recent wins or issues]
ASK / OUTCOME:[What we want to leave with]
AVOID:        [Sensitive topics]
```

### Room run sheet (per room, per day)

| Time | Customer | Executive(s) | Account lead | Room host | Status |
|---|---|---|---|---|---|

### Post-meeting follow-up

| Meeting | Commitments made | Owner | Due | Logged in CRM |
|---|---|---|---|---|

## Where AI fits

- Drafting briefing cards from the intake answers and CRM notes
- Producing the daily changes digest from the master schedule
- Turning meeting notes into the follow-up table (see [ai-executive-ops-playbook](https://github.com/sashaspinella/ai-executive-ops-playbook))

---

*Part of [Sasha Spinella's](https://github.com/sashaspinella) portfolio.*
