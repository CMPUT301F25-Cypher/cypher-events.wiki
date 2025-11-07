
# Part 3: Scrum Sprint Planning Meetings and Reviews

> Team lanes: **Entrant** (Pratyush, Vrinda, Kabir) • **Organizer** (Kanav, Tharushi) • **Admin/Infra** (Manas)  — Tech: Android (Java), Firestore, CI on PRs.

---

## Sprint 1: Oct 21–27

### Planning Meeting
**Scope focus:** UX + Architecture prep (UI mocks, storyboards, connectivity)

**User Stories Planned and Assigned (with estimated time cost)**
- **Pratyush:** Design UI + stub writes for join/leave waitlist — **US 01.01.01, US 01.01.02** *(6h)*
- **Vrinda:** Event list & filters UI scaffolding — **US 01.01.03, US 01.02.01** *(6h)*
- **Kabir:** Profile form + details view wiring — **US 01.02.02 (update), US 01.06.02** *(6h)*
- **Tharushi:** Event creation form + QR preview; registration window UI — **US 02.01.01, US 02.01.04** *(6h)*
- **Kanav:** Capacity rules & replacement flow draft — **US 02.03.01, US 02.05.03** *(6h)*
- **Manas:** Firebase project + dev rules; CI pipeline; seed script *(5h)*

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
- **Pratyush:** Implement join/leave waitlist (optimistic UI, undo) — **US 01.01.01, US 01.01.02** *(10h)*
- **Vrinda:** Invitation accept/decline flows — **US 01.05.02, US 01.05.03** *(10h)*
- **Kabir:** Profile update + signup from details (QR deep link) — **US 01.02.02, US 01.06.02** *(10h)*
- **Tharushi:** Create event (server-side QR payload) + enforce registration window — **US 02.01.01, US 02.01.04** *(10h)*
- **Kanav:** Capacity limit + replacement draw — **US 02.03.01, US 02.05.3** *(11h)*
- **Manas:** Admin remove events + CI enhancements — **US 03.01.01** *(8h)*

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
- **Pratyush:** Hardening join/leave; add history hook — **US 01.01.01, US 01.01.02, US 01.02.03 (if time)** *(8h)*
- **Vrinda:** Event list perf + filter basics — **US 01.01.03, US 01.02.01** *(8h)*
- **Kabir:** Notifications opt‑out; second‑chance selection — **US 01.04.03, US 01.05.01** *(8h)*
- **Tharushi:** Poster upload/update; QR scan confirm — **US 02.04.01, US 02.04.02** *(9h)*
- **Kanav:** Geo map + toggle; invited list + CSV export — **US 02.02.02, US 02.02.03, US 02.06.01, US 02.06.05** *(12h)*
- **Manas:** Admin remove entrants/images; finalize CI + rules — **US 03.02.01, US 03.03.01** *(8h)*

### Sprint Retrospective
**What went well?** Stabilized core flows; documentation (UML, Javadoc, storyboards) now aligned with code.**What could be improved?** More automation for demo data; earlier integration testing on lab machines.

### Sprint Review
**Work completed**
- Tagged Part 3 release build; demo script; updated wiki pages (Backlog, UML, Storyboards, Tests).

**Work not completed**
- Some stretch (history view, full notifications) postponed to Part 4.

**Current system state**
- Stable prototype with CI; ~50% requirement coverage and live Firestore backend.
