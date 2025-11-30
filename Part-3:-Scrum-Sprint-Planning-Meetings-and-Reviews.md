
# Part 3: Scrum Sprint Planning Meetings and Reviews

> Team lanes: **Entrant** (Pratyush, Vrinda, Kabir) • **Organizer** (Kanav, Tharushi) • **Admin/Infra** (Manas)  — Tech: Android (Java), Firestore, CI on PRs.

---

## Sprint 1: Oct 21–27

### Planning Meeting
**Scope focus:** UX + Architecture prep (UI mocks, storyboards, connectivity)

**User Stories Planned and Assigned (with estimated time cost)**
- **Pratyush:** Design UI + stub writes for join/leave waitlist - **US 01.01.01, US 01.01.02** 
- **Vrinda:** Event list & filters UI scaffolding - **US 01.01.03, US 01.02.01** 
- **Kabir:** Profile form + details view wiring - **US 01.02.02 (update), US 01.06.02** 
- **Tharushi:** Event creation form + QR preview; registration window UI - **US 02.01.01, US 02.01.04** 
- **Kanav:** Capacity rules & replacement flow draft - **US 02.03.01, US 02.05.03** 
- **Manas:** Firebase project + dev rules; CI pipeline; seed script 

### Sprint Retrospective
**What went well?** Reached alignment on navigation, produced first-pass mocks, verified Firestore connectivity.**What could be improved?** Earlier acceptance criteria per story; tighten estimate ranges.

### Sprint Review
**Work completed**
- Initial storyboard covering Entrant/Organizer/Admin.
- Firestore read/write demo; repo CI building on PRs.
- Backlog v1 with IDs, risk, and halfway tagging.

**Work not completed**
- Filters not wired to live query; no poster upload yet.

**Current system state**
- App skeleton with navigation and stubbed data flows; CI green.

---

## Sprint 2: Oct 28–Nov 3

### Planning Meeting
**Scope focus:** Implement ~half of MUST stories with Firestore; start tests/UML

**User Stories Planned and Assigned (with estimated time cost)**
- **Pratyush:** Implement join/leave waitlist (optimistic UI, undo) - **US 01.01.01, US 01.01.02** 
- **Vrinda:** Invitation accept/decline flows - **US 01.05.02, US 01.05.03** 
- **Kabir:** Profile update + signup from details (QR deep link) - **US 01.02.02, US 01.06.02** 
- **Tharushi:** Create event (server-side QR payload) + enforce registration window - **US 02.01.01, US 02.01.04** 
- **Kanav:** Capacity limit + replacement draw - **US 02.03.01, US 02.05.3** 
- **Manas:** Admin remove events + CI enhancements - **US 03.01.01** 

### Sprint Retrospective
**What went well?** Delivered vertical slices for Entrant join/leave and Organizer create event; added first intent/unit tests.**What could be improved?** Earlier pairing on high‑risk stories; expand test data realism.

### Sprint Review
**Work completed**
- Entrant join/leave; Organizer create event + registration window; Admin remove event.
- Tests running in CI; UML v1 drafted; Javadoc headers started.

**Work not completed**
- Replacement draw edge cases; notifications opt‑out.

**Current system state**
- Prototype with server connectivity supporting ~half of **MUST** scope.

---

## Sprint 3: Nov 4–Nov 8

### Planning Meeting
**Scope focus:** Polish for Part 3 checkpoint; extend coverage; demo readiness

**User Stories Planned and Assigned (with estimated time cost)**
- **Pratyush:** Hardening join/leave; add history hook - **US 01.01.01, US 01.01.02, US 01.02.03 (if time)** 
- **Vrinda:** Event list perf + filter basics - **US 01.01.03, US 01.02.01** 
- **Kabir:** Notifications opt‑out; second‑chance selection - **US 01.04.03, US 01.05.01** 
- **Tharushi:** Poster upload/update; QR scan confirm - **US 02.04.01, US 02.04.02** 
- **Kanav:** Geo map + toggle; invited list + CSV export - **US 02.02.02, US 02.02.03, US 02.06.01, US 02.06.05** 
- **Manas:** Admin remove entrants/images; finalize CI + rules - **US 03.02.01, US 03.03.01** 

### Sprint Retrospective
**What went well?** Stabilized core flows; documentation (UML, Javadoc, storyboards) now aligned with code.**What could be improved?** More automation for demo data; earlier integration testing on lab machines.

### Sprint Review
**Work completed**
- Tagged Part 3 release build; demo script; updated wiki pages (Backlog, UML, Storyboards, Tests).

**Work not completed**
- Some stretch (history view, full notifications) postponed to Part 4.

**Current system state**
- Stable prototype with CI; ~50% requirement coverage and live Firestore backend.



## Nov 18 – Workflow Enforcement

- All communication must happen on the course server.
- Team members must announce “I’m working on ___” before starting tasks.

### Git workflow:
- Pull from **main** -> update your branch -> fix merge conflicts.
- Implement the user story -> commit -> create PR.
- Get one teammate to review -> merge to **main** -> announce completion.

### Demo reminders:
- Add TA to Firebase and remove old Firebase data before demo.
- Fix invite flow (should not auto accept).
- Ensure profile deletion still leaves the app functional.
- Connect notification logic (selected/not selected; opt-in/opt-out).
- Connect total entrants count to UI.
- Admin functionality exists but must be integrated into UI.
- Tests, UML, and storyboards must be continuously updated.
- Backlog must have labels, assignments, and clear statuses.

### Nov 18 – Individual Responsibilities:
- **Vrinda:** review Kanav’s PR and push to main; implement notifications (selected/not selected, opt-in/opt-out); update backlog.  
- **Kanav:** integrate code from Kanav/Vrinda/Tharushi into the app; push integrated branch and create PR; begin lottery system (entrant status per event + waiting/approved/cancelled lists); work on US 1.5.1.  
- **Tharushi:** poster uploading; QR code functionality; responsible for all deliverables except UML.  
- **Manas:** admin functionality work.  
- **Kabir:** admin functionality work.  
- **Pratyush:** user stories 1.5.4, 2.6.2, 2.6.1, 2.6.3.


## Nov 25 – Final Prep

### 8 remaining user stories.

### Demo structure:
- **1 min** setup  
- **3 min** presentation  
- **1 min** Q&A  
- Must demonstrate Entrant, Organizer, and Admin flows.
- Plan device switching/emulator setup; practice the full demo beforehand.

### Sprint assignments for this week:
- **Vrinda:** tests, UML updates, merge conflict resolution, UI, US 1.1.4  
- **Kanav:** map (2.2.2), invited list/CSV export (2.2.3)  
- **Tharushi:** UI with Vrinda, poster upload + QR (ongoing)  
- **Kabir:** notifications decline flow (1.5.3), wiki updates  
- **Manas:** admin stories (2.2.1), CI integration  
- **Pratyush:** entrant flows (1.1.2 and linked stories)  

- Everyone is responsible for their own comments, Javadocs, and tests.
- Review backlog + Excel sheet and assign yourself to the appropriate items.

