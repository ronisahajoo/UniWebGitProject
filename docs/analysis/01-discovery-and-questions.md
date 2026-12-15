# CampusHub: Discovery Analysis & Clarification Questions

Working document, 9 December 2026. Updated 14 December 2026 after all Part 4 answers (A to E).
Parts 1 and 2 below now reflect those answers. Where Part 4 says something different from an older line, **Part 4 wins**. Part 1.1 to 1.3 are kept as the original student analysis.
Source: `docs/project-brief.txt` (draft of 8 Oct 2026) and `docs/project-brainstorming.txt`.
Anything marked `[ASSUMPTION]` is a guess, not a decision.

---

## Part 1: Student-in-Need Analysis

### 1.1 Personas and their worst moments

| Persona | Worst moment the hub must fix | What the brief covers | What's still missing |
|---|---|---|---|
| **First-year, week 1** | "Where is LT2? Class starts in 6 minutes and I don't know my group." | Timetable, map with directions | Knowing which group they're in; a "next class + where + how long to walk" view; a freshers/orientation mode; search ("library", "LT2") |
| **Commuter** | Travels 1h for a 9am class that was cancelled at 7am. | CR/VCR replacement classes | **Cancellations and room changes**, not just replacements; urgent alerts that arrive *before* they leave home; transport (future) |
| **Club member** | Misses a club event because the poster was only on WhatsApp. | Clubs, events feed, email reminders | RSVP / "going"; capacity and registration; adding to a personal calendar (.ics / Google Calendar); club-only (non-official) announcements |
| **Club president** | Event approval takes too long; the poster goes out late. | Event request → marketing approval | Status tracking (submitted / approved / rejected + reason); a turnaround time; editing after approval; handing the role to next year's president |
| **CR / VCR** | Lecturer moves a class at the last minute; 60 classmates message them. | Can update replacement classes | Cancel and room-change actions; a cohort announcement; proof of who changed what; what happens if the CR and VCR both edit |
| **Visitor / prospective student / parent** | "Is the cafeteria open? Where is the admin block?" | Opening hours, map, events without login | Holiday and exception hours; accessible routes; parking and entrances |
| **Stressed student in exam period** | "When and where is my exam? Does this society event clash with my revision?" | Planner, clash alerts | **Exam timetable** (not mentioned anywhere); a term calendar (teaching weeks, holidays); notification quiet mode |

### 1.2 Friction points left in the v1 feature list

1. **Timetable source of truth is undefined.** The brief says students "choose a course and see the timetable", and CRs/VCRs update replacements. Nobody is named as entering the *base* timetable, or as handling electives, tutorial groups or labs. A student's timetable is rarely just "course + year".
2. **Only replacements are covered.** Cancellations, room changes, lecturer changes and one-off extra sessions are as common and more urgent.
3. **Email-only notifications are slow for urgent changes.** Email suits "event tomorrow". It's poor for "class cancelled in 1 hour". "ALL important notifications via email" also risks students learning to ignore the emails.
4. **Clash alerts against "due assignments" have no data source.** Assignments only arrive with the *future* "Event and assignment links" feature. **This is a contradiction in the brief** (see Q5).
5. **Who can submit events is inconsistent:** "posted only by the marketing admin", "Marketing team adds and approves", "club president posts a request", "visitor requests an upload".
6. **Community chat is the riskiest v1 feature** (moderation, abuse, real-time infrastructure), and the brief says the least about it ("e.g. nightvault socials tab").
7. **The feed order is ambiguous.** "Most recent events at top" could mean most recently *posted* or *soonest happening*. Countdowns suggest the second.
8. **Opening hours go stale.** Without an owner and a "last updated" date, users stop trusting them after the first wrong entry.
9. **Facreps have no role.** "Facrep updates" is a feature, but faculty reps don't appear in the Users & Access table.
10. **The map's "walking directions" and "live event locations" could each be a project on their own.** They need scoping (see Q41–43).

### 1.3 Daily needs missing from the brief (candidates; validate in Part 4C)

- **Exam timetable** and assessment dates (venue, time, possibly seat or room allocation).
- **"Today" / "Next up" card**: next class, room, walking time, any change since yesterday.
- **Change log on the timetable**: "Changed by VCR (Year 2 CS) at 07:12: Room LT1 → LT3".
- **Term calendar**: semester dates, teaching-week numbers, public holidays, exam period.
- **Club RSVP, capacity, and "add to my calendar"** (.ics export: high value, low effort).
- **Notification centre** (in-app) plus per-category preferences, digest mode and quiet hours.
- **Moderation tools**: report, hide, mute, block, community rules, admin review queue.
- **Low-signal / offline**: last-loaded timetable and map available without a connection (PWA cache).
- **Accessibility on the map**: step-free routes, lifts, ramps, accessible toilets; plus toilets, prayer rooms, ATMs, printers, parking, bus stops.
- **Global search** across buildings, rooms, clubs, events and courses.
- **Trust signals**: "Official" badge, source, and "last updated" on every timetable, opening-hours and event entry.
- **Role handover** each academic year (new club president, new CR/VCR).

### 1.4 Phasing (updated with the Section C, D and E answers)

| Phase | Scope | Why |
|---|---|---|
| **v1 (closed private test)** | Accounts and roles (university email, verified); programme/year/class timetables with replacements, cancellations and room changes by CR/VCR; "Today / Next up" card; term calendar; clubs and club pages; event submission (president/PRO, Student Union, facrep) → approval → feed with countdowns; email reminders before events with per-category toggles; clash alerts **against classes only**; in-app urgent banner and in-app notification inbox; opening hours; hand-placed campus map (buildings, vending machines, classrooms, water dispensers) with Google Maps link-out for directions; global search (basic); "Official" badge and "last updated"; facrep updates with a public trail | Each item solves a listed use case, and a student team can build it |
| **v1.1** | Urgent class-change **email**; email summary/digest and quiet hours; RSVP / "Interested"; .ics / Google Calendar export; club-only announcements; exam timetable; offline/PWA cache; planner (personal, overlays timetable); community post feed with comments and moderation | Valuable, but each adds real complexity |
| **Later (v2)** | Push notifications; extra map layers (toilets, lifts, accessible routes, prayer rooms, ATMs, printers, parking, bus stops, food); pre-drawn walking routes; indoor/room detail and building photos; freshers/orientation mode; assignment links and assignment clash alerts; transport/bus times; camera navigation; French language | Needs data the team doesn't have, or advanced tech |

Context: there is **no deadline and no individual task assignment** (Q48). The team is producing documentation first, and v1 is a closed test for contributors Roni allows, hosted as one private copy. v1 launches with only the timetables Roni already has.

---

## Part 2: Requirements Engineering & System Design

### 2.1 Functional requirements (by module, updated)

IDs are provisional. **M** = must (v1), **S** = should (v1.1), **C** = could (later). `Q#` points to the answer in Part 4.

**AUTH: Accounts**
- AUTH-1 (M) A student registers with a **university student email** and verifies it. Programme, year and class are self-declared. Student-only platform; staff accounts are out of scope. (Q9)
- AUTH-2 (M) Users log in, log out and reset a password.
- AUTH-3 (M) An admin assigns or revokes elevated roles (Club President, Marketing/PRO, CR/VCR, Facrep, SU officer). A club president's role sits on their personal account; handover is done by admin. (Q10)
- AUTH-4 (M) One account can hold several roles, each with a scope (e.g. CR *for BSc CS Year 2*; President *of Robotics Club*).
- AUTH-5 (M) There is **no automatic role expiry**. Each academic year the user is prompted to update programme, year, class and clubs. If they lapse or change, their elevated roles (CR/VCR, president, PRO, facrep) end and admin must assign them again. (Q21)

**TT: Timetables and term calendar**
- TT-1 (M) A student sets programme, year and class (group); electives are optional. Their week view loads by default. (Q12)
- TT-2 (M) Class timetables are **public**: anyone, including visitors, can view a cohort's timetable after selecting a class. (Q7)
- TT-3 (M) A CR/VCR can add a replacement, cancel a session or change its room/time, **only for their own cohort**. (Q16, Q22)
- TT-4 (M) Every change records who made it, when, the old value, the new value and an optional reason. The change is visible to the cohort.
- TT-5 (M) A change to a session within the next 24 h shows an urgent **in-app banner** and appears in the notification inbox. Urgent email is v1.1; push is later. (Q23)
- TT-6 (M) An admin imports the base semester timetable from a spreadsheet each semester. v1 launches with only the timetables Roni already has. (Q11)
- TT-7 (M) "Today / Next up" card: next class, room, walking time, and any change since yesterday. (Q25)
- TT-8 (M) Admin-managed term calendar: semesters, teaching weeks, holidays, exam period. (Q26)
- TT-9 (S) Exam timetable view. (Q24)

**CLUB: Clubs**
- CLUB-1 (M) Browse the club directory; view a club page (description, committee, events, contact).
- CLUB-2 (M) A student joins or leaves a club. Joining is instant, but a president can mark a club "approval required". (Q15)
- CLUB-3 (M) The president, and the club's marketing/PRO member, edit the club's page, posts and committee list directly. (Q18)
- CLUB-4 (M) The president/PRO submits event requests for their club.
- CLUB-5 (S) The president posts club-only announcements to members (not official events). (Q30)

**EVT: Events and feed**
- EVT-1 (M) An event request requires title, organiser, date/time, venue (linked to a map location), description, optional poster and category.
- EVT-2 (M) **Who can submit:** club presidents/PROs (club events), the Student Union (union events) and facreps (club-less events). Visitors, ordinary students and CR/VCR cannot submit events. (Q6, Q8)
- EVT-3 (M) **Who approves:** the club's PRO for that club's events; the Student Union **president or vice president** for club-less events (the treasurer and secretary cannot); an admin can approve any event, and approves a club's events when that club has no PRO. Reviewers approve, reject with a reason, or request changes. (Q4)
- EVT-4 (M) A marketing member may approve an event they submitted themselves; every self-approval is written to the admin audit log. `[ASSUMPTION]` the same applies to an SU president/VP approving their own submission. (Q19)
- EVT-5 (M) Approved events appear in the feed and calendar. The feed shows upcoming events by **start time (soonest first)** with countdowns, plus a separate "Latest updates" strip for new posts. (Q36)
- EVT-6 (M) After approval, edits to **date, time, venue, or cancellation** send the event back to review and notify attendees. Typo and description edits do not. (Q17)
- EVT-7 (S) RSVP / "Interested" with optional capacity; .ics / Google Calendar export. (Q27, Q28)
- EVT-8 (M) Events happening now are pinned at their venue on the map. (Q43)

**NOTIF: Notifications**
- NOTIF-1 (M) Email reminder before events from clubs the user joined (and, once RSVP exists, events they RSVP'd to). Default 24 h before; the user can add more timings. (Q37) `[ASSUMPTION]` event reminder emails stay in v1 because they are a core brief feature; Q23 moved only the *urgent class-change* email to v1.1.
- NOTIF-2 (M) Per-category on/off toggles for notifications. (Q38)
- NOTIF-3 (M) Clash alert when an event from a club the user joined overlaps a class in their timetable (events they RSVP to once RSVP exists). Classes only; no assignments in v1. (Q5)
- NOTIF-4 (M) In-app notification inbox (centre). (Q29)
- NOTIF-5 (S) Urgent class-change email; daily digest/email summary; quiet hours. (Q23, Q29, Q38)
- NOTIF-6 (C) Push notifications.

**MAP: Campus map, hours, search**
- MAP-1 (M) Clickable campus map with hand-placed points: buildings, classrooms, vending machines, water dispensers. Extra layers are later. (Q32)
- MAP-2 (M) Selecting a place shows details (name, opening hours, events there today). **No building/classroom photos and no indoor detail for now**; a room → building lookup covers only the rooms Roni supplies. (Q42)
- MAP-3 (M) Directions are an "Open in Google Maps" link-out. Pre-drawn routes are later. (Q41)
- MAP-4 (C) Camera navigation; full routing graph.
- SRCH-1 (M) Basic global search across rooms, buildings, clubs and events. (Q33)
- HRS-1 (M) Opening hours per venue, with exceptions (holidays, special hours) and "open now / closes in 20 min".
- HRS-2 (M) Opening hours are edited by **admin only**, with a "last updated" stamp. (Q44)
- TRUST-1 (M) Timetable entries, hours and events show an "Official" badge and "last updated". (Q34)

**FAC: Facrep updates**
- FAC-1 (M) A facrep (separate role, admin-appointed) posts updates; they are visible to all logged-in students and filterable by faculty. (Q13)
- FAC-2 (M) Facreps can submit club-less events (EVT-2).
- FAC-3 (M) A facrep's **deleted posts are kept hidden**, visible only to the owner and admin. The public trail is a log of actions and achievements and never shows deleted posts. (Q14)
- FAC-4 (M) Trail entries come from two sources: published posts are added automatically, and a facrep can submit an "achievement" entry (title and short description) that stays pending until an admin confirms it. Only confirmed, undeleted entries show publicly; edits keep their history. `[ASSUMPTION]` no student "report this entry" button in v1.

**SOC: Community** (v1.1; Q39)
- SOC-1 (S) A social feed of posts with comments, modelled on the Night Vault socials tab: communities (e.g. Off Topic, Exams, Education; clubs could have their own), post with text and optional image, upvote/downvote, comment count, save/bookmark, post search and a recent-posts panel.
- SOC-2 (S) Report content; admins and club presidents (in their own spaces) hide or restore; no anonymous posting. (Q40)
- SOC-3 (S) Community rules accepted on first use.

**PLAN: Planner** (v1.1; Q45)
- PLAN-1 (S) Personal planner blocks (revision, tasks) that auto-overlay the timetable; private, not shareable.

**GEN: General**
- GEN-1 (M) English only. (Q46)
- GEN-2 (M) Responsive, mobile-first website. PWA later. (Q47)
- GEN-3 (M) v1 is hosted as one private, password-protected copy for allowed contributors; there is no separate demo mode and no in-app invite system.

### 2.2 Non-functional requirements (draft)

| Area | Requirement |
|---|---|
| **Usability** | Mobile-first responsive layout; the most common task (see today's timetable) within 2 taps of login |
| **Performance** | Timetable and feed render in < 2 s on a 4G phone; map usable on mid-range Android |
| **Availability** | Read-only content (timetable, hours, map) served from cache if the backend is slow (PWA, v1.1). v1 runs as one private copy for a closed test |
| **Accessibility** | WCAG 2.2 AA: keyboard navigation, contrast, alt text on posters, screen-reader-labelled map |
| **Security** | Passwords hashed (bcrypt/argon2); RBAC enforced **server-side**; role scope checked on every write; rate limiting on login and chat; every self-approval of an event is audit-logged |
| **Privacy** | Compliant with the Mauritius Data Protection Act 2017 `[ASSUMPTION: UoM]`; club membership and RSVPs not public by default; data export and account deletion |
| **Auditability** | Timetable changes, event approvals (including self-approvals), role changes and facrep posts are logged and can't be altered. Deleted facrep posts are retained (hidden) |
| **Email** | Uses a transactional email provider; handles bounces; unsubscribe link per category |
| **Maintainability** | Content (hours, map points, courses) editable by admins without code changes |

### 2.3 Role-based access control (updated matrix)

Legend: ✅ allowed · 🔸 own scope only · ❌ not allowed

Roles are additive. **Student** is the base role; every elevated role below sits on a student account.

| Capability | Visitor | Student | Club President | Marketing (Club PRO) | CR / VCR | Facrep | SU president / VP | SU treasurer / secretary | Admin |
|---|---|---|---|---|---|---|---|---|---|
| View events feed, calendar, map, opening hours | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| View any class timetable (after selecting a class) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Set own programme/year/class, get personal timetable | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Join clubs, get reminders and clash alerts | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Submit event request | ❌ | ❌ | 🔸 own club | 🔸 own club | ❌ | ✅ club-less | ✅ union events | ✅ union events | ✅ |
| Approve / reject / publish events | ❌ | ❌ | ❌ | 🔸 own club's events (self-approval allowed, logged) | ❌ | ❌ | 🔸 club-less events | ❌ | ✅ any |
| Edit club page and posts | ❌ | ❌ | 🔸 own club | 🔸 own club | ❌ | ❌ | ❌ | ❌ | ✅ |
| Change timetable sessions (replace, cancel, move) | ❌ | ❌ | ❌ | ❌ | 🔸 own cohort | ❌ | ❌ | ❌ | ✅ |
| Post facrep updates | ❌ | ❌ | ❌ | ❌ | ❌ | 🔸 own faculty | ❌ | ❌ | ✅ |
| See deleted facrep posts | ❌ | ❌ | ❌ | ❌ | ❌ | 🔸 own posts | ❌ | ❌ | ✅ |
| Use community feed (v1.1) | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Moderate community feed (v1.1) | ❌ | ❌ | 🔸 own club space | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Edit opening hours, map points, term calendar | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Import base timetable | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Assign roles, suspend accounts, read audit log | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |

Rules: admin can act as every role and all admin actions are logged (Q20). Elevated roles end if the user lapses or changes programme/year/class/club at the yearly profile prompt, and admin must reassign them (Q21).

Design principle: **roles are additive and scoped.** One person can be Student + CR (Year 2 CS) + President (Robotics Club). Permission checks combine "has role" with "the role's scope matches the target".

### 2.4 State machines to define in the UML deliverable

**Event request**
`Draft → Submitted → Under Review → {Changes Requested → Submitted} | Rejected | Approved → Published → {Updated (→ Under Review only if date, time or venue changed)} → Completed | Cancelled`
Reviewer by event type: club event → that club's PRO; club-less event → SU president/VP; admin can review any. Self-approval is allowed and audit-logged.
Edge cases: edits after reminders were sent; cancelling after people RSVP'd; two reviewers acting at once; a past event that was never approved (auto-expire); a submitter whose elevated role lapses while the request is pending.

**Timetable session change**
`Scheduled → {Cancelled | Moved (time/room) | Replaced} → (Amended again) → Past`
Edge cases: CR and VCR edit at the same moment (last write wins vs locking); a change inside the 24-hour banner window (banner only in v1); a change to a recurring session (this week only, or all weeks); undo of a mistaken cancellation; the base timetable is re-uploaded after manual changes.

**Club membership**
`Not member → {Member (open club) | Pending (club marked "approval required")} → Left / Removed`
Edge cases: the president leaves the club; the club is deactivated; a member is removed for misconduct.

**Account and role**
`Unverified → Active → {Suspended ↔ Active} → Graduated / Deactivated → Deleted`
Role: `Assigned (scope) → Active → Ended (user lapsed or changed at the yearly prompt) / Revoked / Handed over → Reassigned by admin`
Edge cases: a graduating president with pending event requests; a CR who changes cohort; role held on a personal account, never a shared club login (Q10).

**Community post**
`Posted → {Reported → Hidden / Restored} → Deleted (by author or moderator)` (v1.1)

**Facrep post**
`Draft → Published → {Edited (versioned)} → Deleted by owner (hidden: visible to owner + admin only; never in the public trail)`

### 2.5 Technical feasibility notes

| Feature | Feasibility for a student team | Note |
|---|---|---|
| Timetable + CR changes | High | Core CRUD. The hard part is the data model (sessions, recurrence, groups, exceptions) |
| Event workflow | High | A clean state machine and a good UML showcase |
| Email reminders | Medium | Needs a scheduler (cron/queue) and an email provider (free tiers exist); preferences multiply the cases |
| Clash detection (classes) | Medium | Interval-overlap check; recurrence and exceptions add complexity |
| Clash with assignments | Low (v1) | No assignment data; Moodle/LMS integration is unlikely in scope |
| Static clickable map + points of interest | High | SVG or Leaflet with a custom image overlay. Points are hand-placed; there is no data or photos for buildings and classrooms yet (Q42) |
| Walking directions | High (v1: link-out) | v1 uses an "Open in Google Maps" link (Q41). Pre-drawn paths later; a real routing graph is a project in itself |
| Live event locations | Medium | Really just "events happening now, pinned at their venue"; truly live tracking is out of scope |
| Community chat (real-time) | Low–Medium | WebSockets plus moderation plus abuse handling. A threaded "socials" post board is much cheaper |
| Camera navigation | Very low | AR plus indoor positioning; keep as a vision item |
| Stack (confirmed, Q49) | — | React front end, Node/Express back end, **PostgreSQL** database. Chosen because timetables, clubs and roles are relational and clash checks are time-overlap queries. HTML/CSS first for prototypes |

### 2.6 How the deliverables should be structured (proposal)

**A. Polished project brief** (`docs/polished-brief.md`, exportable to PDF/slides)
1. Problem & evidence (student pain points) · 2. Vision & name · 3. Personas · 4. Feature set by phase · 5. Roles & permissions summary · 6. Key use cases / user stories · 7. Scope, assumptions, risks · 8. Tech approach (brief) · 9. Team & timeline

**B. UML user workflows** (`docs/uml-user-workflows.md`)
- **Use case diagram**: all actors, with inheritance (Student ← Club President, CR/VCR, etc.) and include/extend relationships.
- **Activity diagrams with swimlanes** (one per key flow): onboarding & course selection; event request → approval → publish → reminder; CR/VCR timetable change → notifications; clash alert; visitor checks opening hours / map; chat report → moderation; role assignment / handover.
- **State machine diagrams**: event, timetable session, account/role (from 2.4).
- **Permission/validation tables** next to each flow (inputs, validation rules, who can act, error paths).
- Format: **Mermaid** (renders on GitHub; version-controlled). `[ASSUMPTION]` Q51; no lecturer requirement, for the team's own understanding.

**C. UI prototypes** (`docs/ui-prototypes/`)
Proposed screens: Landing/visitor home · Login/register · Onboarding (choose course/group/clubs) · Dashboard "Today" · Timetable week view (+ change banner) · CR/VCR edit session · Feed & event detail · Event request form · Marketing review queue · Club directory & club page · Campus map + place panel · Opening hours · Notification settings · Community/socials · Admin role management.
Format: `[ASSUMPTION]` clickable low-fidelity HTML pages (Q52).

---

## Part 3: Repository housekeeping found during review

1. **Not in this repo.** `.claude/agents/qa-expert.md` and `documentation-engineer.md` begin with a **"Shift & Spectrum project note"** copied from another project. It mentions three.js, `docs/decisions/` and tickets, and tells the agent to "work autonomously, do not stop to ask". That contradicts this repo's CLAUDE.md rule to clarify first. Recommend removing the note or rewriting it for CampusHub.
2. Those agents weren't loaded in this session (they may need a Claude Code restart). CLAUDE.md also says "No custom skills or sub-agents are installed yet", which is now out of date.
3. The brief's summary line is missing the product name ("…opening hours in many different places. puts it all in one website."), and the header reads "Name: Project Brief".
4. `Project Brainstorming.txt` sat at the repo root while CLAUDE.md expects source notes under `docs/`. **Done:** moved to `docs/project-brainstorming.txt`.
5. **Housekeeping (Q54: yes):** brief name fixed, CLAUDE.md roles updated, brainstorm moved. The agent files (`.claude/agents/`) are not in this repo, so there was nothing to fix here; fix them where they live.

---

## Part 4: Clarification & Q&A Gate

Answer by number. Each question has a **suggested default**. Replying "default" (or "accept all defaults in B") is fine.

### A. Must-Clarify Blockers

1. **Is this a documents-only assignment, or will you also build it?** The deliverables listed are a brief, UML and UI prototypes. *documents now, build later. Design for buildability.* 
2. **Product name:** keep "CampusHub" as the working name, or are you choosing a final one? *keep CampusHub but still open for change.*
3. **Is this specifically the University of Mauritius?** This affects faculty structure, the data protection law, local venues (Badshaah) and holidays. *yes, UoM.*
4. **Who is "Marketing Team (Club PRO)"?** (a) one central university/student-union marketing team that approves *all* events, or (b) each club's PRO, who approves their own club's events? The brief says both ("marketing admin" vs "club PRO"). *answer: (b) each club's PRO approves their own club's events.* **Follow-up confirmed:** events with no club are approved by the Student Union president or vice president, who send the official event emails. An admin can also approve any event. **Student Union (SU) is its own role** with positions: president, vice president, treasurer, secretary. Only the president and vice president can approve club-less events; the treasurer and secretary cannot.
5. **Clash alerts "with due assignments":** v1 has no assignment data (assignment links are a future feature). Drop assignments from v1 clash alerts, or should students enter their own deadlines in the planner? *answer: v1 checks classes only; deadlines come later via the planner.*
6. **Who can submit event requests?** Visitor (brief says yes), president (yes), ordinary student (unclear), CR/VCR/facrep (unclear). *Default: presidents/PROs for club events; any student or visitor may *request*; all go through marketing.* keep default but students or visitors cannot make requests **Follow-up confirmed:** CR/VCR cannot submit events. Facreps can (they organise events without a club). Presidents/PROs submit club events; the Student Union submits union events.
7. **Can visitors see any timetables?** The brief lets visitors browse "schedules", but the brainstorm says group timetables need a login. *Default: visitors see opening hours only, not class timetables.* do not keep default; visitors can see timetable when they select a class they want to see their timetable. **Confirmed:** class timetables are public.
8. **Visitor event requests:** who are these visitors (external companies, alumni, the public?), and what verification is needed? ~~*Visitors are anyone that enters the website. name + email + email verification + CAPTCHA, marked "external".*~~ **Superseded by Q6: visitors cannot submit event requests, so this flow is dropped.**
9. **Registration:** university email only, or any email? Does an admin approve accounts? *Default: university email domain with verification; no manual approval.* keep default **Follow-up confirmed:** programme, year and class are self-declared for now. Student-only platform; staff-domain accounts are out of scope for now.
10. **Club president "assigned credentials":** a shared club login passed on each year, or a role added to the president's personal student account? *Default: role on their personal account, with handover by admin. Shared logins break the audit trail.* keep default
11. **Who enters the base semester timetable,** and from what source (university PDF, spreadsheet, manual entry)? *Default: admin imports a spreadsheet each semester; CR/VCR handle changes only.* keep default
12. **How granular is a student's timetable?** Programme + year only, or also groups (tutorial/lab) and electives/modules? *Default: programme + year + group, with optional electives.* keep default
13. **Facreps:** are they a separate role? Who appoints them, and who reads their updates (their faculty, or everyone)? *Default: separate role, admin-appointed, updates public to all logged-in students, filterable by faculty.* keep default
14. **Facrep "trail":** does it mean (a) posts can't be deleted and edits are versioned, (b) a public log of their actions/achievements, or (c) both? *Default: (a).*answer: i would prefer that deleted posts by the owners are kept hidden privatey for that user only, and the trail is a public log of their actions/achievements not showing the deleted posts. **Confirmed:** admins can see deleted posts (private to owner + admin; never in the public trail).

### B. Roles & Permissions

15. Joining a club: instant, or approved by the president? *Default: instant for open clubs; president can mark a club "approval required".* keep default
16. Can a CR/VCR change timetables **only for their own cohort**? *Default: yes, own cohort only.* keep default
17. After approval, which event edits go back to marketing review? *Default: changes to date, time or venue, and cancellation, trigger re-review and notify attendees; typo and description edits don't.* keep default 
18. Can marketing edit a club's page or posts directly, or only events? *Default: events only.* dont keep default: marketing can edit their club's page or posts directly.
19. Can a marketing member approve an event they submitted themselves? *Default: no, a second reviewer or an admin is needed.* do not keep default; a marketing member can approve their own event they submitted. Self-approval is allowed but every self-approval is written to the admin audit log. [ASSUMPTION: a president's submission needs no separate PRO approval beyond this.]
20. Can an admin act as every role, or only manage accounts and content? *Default: admin can do everything, and all admin actions are logged.* keep default
21. Does a user's role end automatically when the academic year ends? *Default: yes, each role has an expiry date and admin renews it.* do not keep default; every academic year, user is prompted to make changes to their profile as to their programme, year, class or club, if any. **Confirmed:** if a user lapses or changes, elevated roles (CR/VCR, president, PRO, facrep) end and admin must assign them again.

### C. New Feature Ideas to Validate (answer: v1 / later / no)

*[ASSUMPTION] Q22, Q24–28, Q30, Q31, Q33–35 follow the suggestions below; only Q23, Q29 and Q32 were changed.*

22. **Cancellations and room changes** by CR/VCR, not only replacements. *Suggest: v1.*
23. **Urgent notifications** for class changes in the next 24 hours: email + in-app, or also SMS/push? *Suggest: v1 email + in-app banner; push later.* **Answer:** in-app banner stays v1; email for urgent changes moves to v1.1; push stays later.
24. **Exam timetable** view. *Suggest: v1.1.*
25. **"Today / Next up" dashboard card** with next class, room and walking time. *Suggest: v1.*
26. **Term calendar** (semesters, teaching weeks, holidays, exam period). *Suggest: v1, admin-managed.*
27. **Event RSVP / "Interested"** with optional capacity. *Suggest: v1.1 (v1 if reminders should go only to interested users).*
28. **Add-to-calendar (.ics / Google Calendar)** for events and the timetable. *Suggest: v1.1.*
29. **In-app notification centre** and **daily digest** option. *Suggest: v1.1.* **Answer:** notification inbox (centre) is v1; the email summary/digest is v1.1.
30. **Club-only announcements** from presidents to members. *Suggest: v1.1.*
31. **Offline/low-signal mode:** cached timetable and map (PWA). *Suggest: v1.1.*
32. **Extra map layers:** toilets, accessible routes/lifts, prayer rooms, ATMs, printers, parking, bus stops, food. *Suggest: v1 for a chosen subset; tell me which.* **Answer:** later. v1 keeps only the core points of interest (buildings, vending machines, classrooms, water dispensers).
33. **Global search** (rooms, buildings, clubs, events). *Suggest: v1, basic.*
34. **"Official" badge + "last updated"** on timetable entries, hours and events. *Suggest: v1.*
35. **Freshers / orientation mode** (guided campus tour, first-week checklist). *Suggest: later.*

### D. UX & Workflow Choices

*[ASSUMPTION] Q36–38, Q40, Q41, Q43–47 keep the defaults below; Q39 and Q42 have notes.*

36. **Feed ordering:** upcoming events by start time (soonest first), or newest posts first? *Default: upcoming by start time; separate "Latest updates" strip.*
37. **Default reminders:** which events trigger emails — events of clubs you joined, events you RSVP'd to, or all official events? Default timing? *Default: joined clubs + RSVPs; 24 h before; user can add more.*
38. **Notification fatigue controls:** per-category on/off, quiet hours, digest? *Default: per-category toggles in v1; digest and quiet hours v1.1.*
39. **Community chat — what is it?** (a) real-time chat rooms (WhatsApp/Discord style), (b) a social feed of posts with comments, or (c) per-club discussion boards? What is the "nightvault socials tab" reference? Please describe or share a screenshot. *Default: (b) post feed, v1.1.* **Answer:** reference is the Night Vault social feed (https://www.night-vault.com/social/feed). **Screenshot received (14 Dec):** a Reddit-style feed. Left: Home, Articles and a list of communities (Off Topic, Exams, Education, All communities). Centre: posts with author, community, age, text and optional image, upvote/downvote score, comment count and a save/bookmark button. Top: post search, Create post, notification bell. Right: a "Recent posts" panel. Posts are shown as "Anon" with a random avatar. So Q39 = (b) post feed with comments, v1.1, organised into communities; per-club discussion boards (c) map naturally onto the communities. Night Vault posts anonymously, but **Q40 stays: no anonymity** (confirmed 14 Dec).
40. **Chat moderation:** who moderates (admin only, or club presidents in their spaces)? Anonymous posting allowed? *Default: admin + club presidents in their own spaces; no anonymity.*
41. **Walking directions scope:** (a) straight-line/landmark guidance on a custom map, (b) pre-drawn routes between buildings, (c) a "Open in Google Maps" link-out, (d) a full routing graph? *Default: custom map for browsing + (c) for directions in v1; (b) later.*
42. **Map indoor detail:** building-level only, or room/floor level inside buildings? *Default: building-level with a room → building lookup ("LT3 is in Building X, 1st floor").* **Answer:** no indoor detail and no building/classroom photos for now, because there is currently no way to get pictures or data of buildings and classrooms. [ASSUMPTION] The map shows only the points Roni can place by hand; the room → building lookup covers only rooms Roni supplies, and photos can be added later.
43. **"Live event locations":** is it enough to pin events at their venue while they're happening? *Default: yes.*
44. **Opening hours owner:** admin only, or venue managers (e.g. cafeteria staff) get a limited account? *Default: admin only in v1.*
45. **Planner:** personal only, or shareable with friends/study groups? Does it auto-fill with classes? *Default: personal, auto-overlays timetable, v1.1.*
46. **Languages:** English only, or also French? *Default: English only.*
47. **Devices:** mobile-first responsive website; any plan for a native app? *Default: responsive web, PWA later.*

### E. Deliverables, Process & Constraints

48. **Deadline and team size**, and who owns which deliverable? *Needed to finalise the phasing.* **Answer:** no deadline and no tasks assigned to specific people. For now the team is only producing documentation.
49. **Stack:** confirm React + Node/Express + MongoDB (from the brainstorm), or are you open to PostgreSQL? *Default: as brainstormed; MongoDB is fine at this scale.* **Answer:** asked for a recommendation. **Confirmed:** React + Node/Express + PostgreSQL.
50. **Phasing:** accept the v1 / v1.1 / v2 split in §1.4? *Default: accept, adjusted by your answers above.*
51. **UML format:** Mermaid in Markdown (renders on GitHub), PlantUML, or draw.io/Lucidchart images? Does your lecturer require specific diagram types (use case, activity, sequence, class, state)? *Default: Mermaid; use case + activity (swimlanes) + state diagrams.* **Answer:** no lecturer; this is for the team's own understanding. [ASSUMPTION] Mermaid with use case, activity and state diagrams.
52. **UI prototype format:** (a) low-fi wireframes as clickable HTML pages, (b) Figma, (c) hand drawings that I describe and structure, (d) ASCII/Markdown wireframes? *Default: (a), which also starts your HTML/CSS learning path.*
53. **Polished brief format:** Markdown in the repo, a Word/PDF document, or slides for presenting? *Default: Markdown source → PDF export, plus a short slide deck if you present.*
54. **Repo housekeeping (Part 3):** may I fix the agent files' foreign note, update CLAUDE.md, fix the brief's missing name, and move the brainstorm into `docs/`? *Default: yes.* **Answer:** yes, done (see Part 3).
