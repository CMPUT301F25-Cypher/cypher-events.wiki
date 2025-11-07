
# CMPUT 301 — Project Part 3
## Sprint Planning & Ownership (Oct 14 — Nov 8)

> This document summarizes our sprint plan from project kickoff to the Part 3 checkpoint. It includes sprint goals, weekly commitments, and an owner‑by‑story plan based on our backlog sheet.

---

## Team & Lanes
- **Entrant features:** Pratyush, Vrinda, Kabir  
- **Organizer features:** Kanav, Tharushi  
- **Admin features:** Manas  
- **Infra/DevEx:** Manas (CI/Firebase), everyone contributes tests & docs

---

## Sprints & Goals

### Sprint 0 — Setup & Requirements (Oct 14–20)
**Goals**
- Form team lanes and assign initial responsibilities.
- Create repo + `doc/` and team file; start CRC cards and backlog.
- Align on UI direction and storyboarding tool (Figma).

**Planned Outcomes**
- Repo & workflow agreed, initial backlog numbered & risked.
- CRC skeleton for core classes; initial UI theme and navigation map.

### Sprint 1 — UX + Architecture Prep (Oct 21–27)
**Goals**
- Finish Product Backlog v1 (IDs, risk, story points, owners).
- Produce UI mockups and storyboard sequences covering key flows.
- Finalize device‑ID approach (no login), plan QR code surfaces.
- Firebase project created; app connects in a stub screen.

**Planned Outcomes**
- Mockups and storyboards posted in wiki and linked from backlog.
- Firebase ready; “hello” read/write path to confirm connectivity.

### Sprint 2 — Halfway Scope Implementation (Oct 28–Nov 3)
**Goals**
- Implement “halfway” set of **MUST** stories across Entrant + Organizer + Admin.
- Branch-based workflow; intent & unit tests for touched classes.
- Start UML class diagram; Javadoc headers for new classes.

**Planned Outcomes**
- Working vertical slices for join/leave waitlist, create event + QR, admin remove event.
- CI green on dev; tests runnable; backlog reflects status/owners.

### Sprint 3 — Checkpoint Polish (Nov 4–Nov 8)
**Goals**
- Reach ~50% of total requirements with server connectivity.
- Complete Javadoc for model layer; update UML + storyboards.
- Prepare 4‑minute demo; ensure build works on lab laptop/emulator.

**Planned Outcomes**
- Tagged Part 3 release build, demo script, and updated wiki sections.
- Test descriptions for each completed user story; realistic seed data.

---

## Halfway Release Scope (targeted)
Entrant:
- **US 01.01.01** Join waiting list for a specific event — _Pratyush_
- **US 01.01.02** Leave waiting list for a specific event — _Pratyush_
- **US 01.02.02** Update profile info — _Kabir_
- **US 01.05.02** Accept invitation — _Vrinda_
- **US 01.05.03** Decline invitation — _Vrinda_
- **US 01.06.02** Sign up from event details view — _Kabir_

Organizer:
- **US 02.01.01** Create event + generate QR code — _Tharushi_
- **US 02.01.04** Set registration period — _Tharushi_
- **US 02.03.01** Limit the number of entrants — _Kanav_
- **US 02.05.03** Draw a replacement if someone cancels — _Kanav_

Admin:
- **US 03.01.01** Remove events — _Manas_

Infra/Shared:
- Device‑based identification (no login) — _All, led by Manas_

---

## Story Ownership Matrix
> Based on the backlog “Who” column.

| US # | Story (abridged) | Owner |
|---|---|---|---|
| 01.01.01 | Entrant: join waiting list for a specific event | Pratyush |
| 01.01.02 | Entrant: leave waiting list for a specific event | Pratyush |
| 01.01.03 | Entrant: see a list of events I can join | Vrinda |
| 01.02.01 | Entrant: filter events by interests/availability | Vrinda |
| 01.02.02 | Entrant: provide personal info (name/email/phone) | Pratyush |
| 01.02.02b | Entrant: update profile info | Kabir |
| 01.02.03 | Entrant: view history of my registered events | Pratyush |
| 01.04.03 | Entrant: opt out of notifications | Kabir |
| 01.05.01 | Entrant: second‑chance selection if an invite is declined | Kabir |
| 01.05.02 | Entrant: accept invitation | Vrinda |
| 01.05.03 | Entrant: decline invitation | Vrinda |
| 01.06.02 | Entrant: sign up from details view | Kabir |
| 02.01.01 | Organizer: create event + QR code | Tharushi |
| 02.01.04 | Organizer: set registration period | Tharushi |
| 02.02.02 | Organizer: map of where entrants joined from | Kanav |
| 02.02.03 | Organizer: enable/disable geolocation requirement | Kanav |
| 02.03.01 | Organizer: limit number of entrants | Kanav |
| 02.04.01 | Organizer: upload/update event poster | Tharushi |
| 02.04.02 | Organizer: update an event poster | Tharushi |
| 02.05.03 | Organizer: draw replacement if someone cancels | Kanav |
| 02.06.01 | Organizer: view list of invited entrants | Kanav |
| 02.06.05 | Organizer: export final entrant list (CSV) | Kanav |
| 03.01.01 | Admin: remove events | Manas |
| 03.02.01 | Admin: remove entrants | Manas |
| 03.03.01 | Admin: remove images | Manas |

> Notes: Additional stories without owners in the sheet remain unassigned or stretch for Part 3 (e.g., notifications & logs).

---

## Sprint Backlogs (per person)

### Pratyush (Entrant)
- S2: 01.01.01, 01.01.02 — join/leave waitlist (with Firestore writes + test stubs)
- S3: 01.02.02, 01.02.03 — profile & history; link to device ID

### Vrinda (Entrant)
- S2: 01.05.02, 01.05.03 — invite acceptance/decline flows + UI states
- S3: 01.01.03, 01.02.01 — event list & filters; integrates with QR deep‑link

### Kabir (Entrant)
- S2: 01.02.02b, 01.06.02 — profile update + signup from details; tests
- S3: 01.04.03, 01.05.01 — notifications opt‑out + second‑chance logic

### Tharushi (Organizer)
- S2: 02.01.01, 02.01.04 — create event (with QR) + registration window
- S3: 02.04.01, 02.04.02 — poster upload/update (storage rules + UI)

### Kanav (Organizer)
- S2: 02.03.01, 02.05.03 — capacity limit + replacement draw
- S3: 02.02.02, 02.02.03, 02.06.01, 02.06.05 — geo features + invited/CSV

### Manas (Admin/Infra)
- S2: Firebase setup, CI, 03.01.01 remove events
- S3: 03.02.01 remove entrants, 03.03.01 remove images; improve seed data

---

## Definition of Done (Part 3)
- Feature slice runs end‑to‑end on emulator with Firestore.
- Test description(s) included (intent and/or unit as applicable).
- Javadoc at class header; major public methods documented.
- Backlog updated: status, labels (priority/risk), assignee.
- Storyboard/UI updated to reflect actual flow.
- UML updated for new/changed classes.

---

## Ceremonies & Tracking
- Weekly sprint plan + lab review with TA (board review and demo of “done” stories).
- Dev branches per person; PRs into `dev` after local tests pass; CI gate.
- Demo checklist owned by feature implementer; team‑wide polish in S3.

---

## Traceability
- Backlog sheet “Who” column informs the Owner table.
- Meeting minutes (Oct 14 → Nov 4) record lane setup, halfway scope, Firebase/CI, and sprint planning expectations.

