# CampusHub: Discovery Analysis & Clarification Questions

Working document, 9 December 2026. Not a final deliverable. Nothing here is settled until the team answers Part 4.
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

### 1.4 Proposed phasing (draft; confirm in Q50)

| Phase | Scope | Why |
|---|---|---|
| **v1 (MVP)** | Accounts and roles; course/cohort timetable (+ cancellations and room changes by CR/VCR); clubs and club pages; event request → approval → feed; event calendar with countdown; email reminders with simple preferences; clash alerts **against classes only**; opening hours; clickable static campus map with points of interest; facrep updates with an audit trail | Each item solves a listed use case, and a student team can build it |
| **v1.1** | Community chat/socials *with moderation*; RSVP; .ics export; in-app notification centre; planner; exam timetable; offline cache | Valuable, but each adds real complexity |
| **v2 / future** | Assignment links and assignment clash alerts; transport times; turn-by-turn routing; live event locations on the map; camera navigation | Needs data the team doesn't have, or advanced tech |

`[ASSUMPTION]` This phasing assumes a semester-length student project with 3–5 developers. Change it if the deadline or team differs (Q48).

---

## Part 2: Requirements Engineering & System Design

### 2.1 Functional requirements (draft, by module)

IDs are provisional. **M** = must (v1), **S** = should (v1.1), **C** = could (later).

**AUTH: Accounts**
- AUTH-1 (M) A student registers with a university email address and verifies it. `[ASSUMPTION]` Q9
- AUTH-2 (M) Users log in, log out and reset a password.
- AUTH-3 (M) An admin assigns or revokes elevated roles (Club President, Marketing, CR/VCR, Facrep, SU officer).
- AUTH-4 (M) One account can hold several roles, each with a scope (e.g. CR *for BSc CS Year 2*; President *of Robotics Club*).
- AUTH-5 (S) Roles expire at the end of the academic year unless renewed.

**TT: Timetables**
- TT-1 (M) A student sets programme, year and group (and electives, if Q12 says yes); their week view loads by default.
- TT-2 (M) Any logged-in student can browse other cohorts' timetables (read-only).
- TT-3 (M) A CR/VCR can add a replacement, cancel a session or change its room/time, **only for their own cohort**.
- TT-4 (M) Every change records who made it, when, the old value, the new value and an optional reason. The change is visible to the cohort.
- TT-5 (M) A change to a session within the next 24 h sends an urgent notification to affected students.
- TT-6 (M) An admin (or a nominated timetable officer) uploads or edits the base semester timetable. `[ASSUMPTION]` Q11
- TT-7 (S) Exam timetable view.

**CLUB: Clubs**
- CLUB-1 (M) Browse the club directory; view a club page (description, committee, events, contact).
- CLUB-2 (M) A student joins or leaves a club. `[ASSUMPTION]` Joining is instant. Q15
- CLUB-3 (M) The president edits their club's page and committee list.
- CLUB-4 (M) The president submits event requests for their club.
- CLUB-5 (S) The president posts club-only announcements to members (not "official events").

**EVT: Events and feed**
- EVT-1 (M) Submitting an event request requires title, organiser, date/time, venue (linked to a map location), description, optional poster and category.
- EVT-2 (M) Marketing reviews requests: approve, reject with a reason, or request changes.
- EVT-3 (M) Approved events appear in the feed and on the calendar, ordered by start time (upcoming first), with countdowns.
- EVT-4 (M) Marketing can publish an official event directly, without a request.
- EVT-5 (M) Editing an approved event sends it back to review, or only "major" changes do (Q17); cancelling notifies interested users.
- EVT-6 (S) RSVP / "interested", capacity, .ics export.
- EVT-7 (M) A visitor event request needs a name, email and verification, and is rate-limited (Q8).

**NOTIF: Notifications**
- NOTIF-1 (M) Email reminder before events the user follows/RSVPs to, or for all of their clubs' events (Q37). Default: 24 h before.
- NOTIF-2 (M) The user picks reminder timing (e.g. 1 week / 1 day / 2 h) and which categories to receive.
- NOTIF-3 (M) Clash alert when a followed event overlaps a class in the user's timetable. Shows both items.
- NOTIF-4 (M) Urgent timetable changes (TT-5) are sent straight away, outside any digest.
- NOTIF-5 (S) In-app notification centre; optional daily digest.

**MAP: Campus map and schedules**
- MAP-1 (M) Clickable campus map: buildings, rooms (by building), vending machines, water dispensers, plus categories from Q32.
- MAP-2 (M) Selecting a place shows details (name, photo, opening hours, events there today).
- MAP-3 (M) Walking directions, scope per Q41.
- MAP-4 (C) Live event locations; camera navigation.
- HRS-1 (M) Opening hours per venue, with exceptions (holidays, special hours) and "open now / closes in 20 min".
- HRS-2 (M) Each venue's hours are maintained by an owner, with a "last updated" stamp.

**FAC: Facrep updates**
- FAC-1 (M) A facrep posts an update to their faculty.
- FAC-2 (M) Posts are never deleted. Edits keep a visible version history; retractions stay visible as "retracted".

**SOC: Community / socials** (phase per Q39)
- SOC-1 Posts or messages in channels (Q39 decides which).
- SOC-2 Report content; moderators hide or restore; users mute or block.
- SOC-3 Community rules accepted on first use.

**PLAN: Planner** (phase per Q45)
- PLAN-1 Personal blocks (revision, tasks) on top of the timetable; private by default.

### 2.2 Non-functional requirements (draft)

| Area | Requirement |
|---|---|
| **Usability** | Mobile-first responsive layout; the most common task (see today's timetable) within 2 taps of login |
| **Performance** | Timetable and feed render in < 2 s on a 4G phone; map usable on mid-range Android |
| **Availability** | Read-only content (timetable, hours, map) served from cache if the backend is slow (PWA, v1.1) |
| **Accessibility** | WCAG 2.2 AA: keyboard navigation, contrast, alt text on posters, screen-reader-labelled map |
| **Security** | Passwords hashed (bcrypt/argon2); RBAC enforced **server-side**; role scope checked on every write; rate limiting on login, visitor requests and chat |
| **Privacy** | Compliant with the Mauritius Data Protection Act 2017 `[ASSUMPTION: UoM]`; club membership and RSVPs not public by default; data export and account deletion |
| **Auditability** | Timetable changes, event approvals, role changes and facrep posts are logged and can't be altered |
| **Email** | Uses a transactional email provider; handles bounces; unsubscribe link per category |
| **Maintainability** | Content (hours, map points, courses) editable by admins without code changes |

### 2.3 Role-based access control (draft matrix)

Legend: ✅ allowed · 🔸 own scope only · ❓ undecided (see question) · ❌ not allowed

| Capability | Visitor | Student | Club President | Marketing (PRO) | CR / VCR | Facrep | Admin |
|---|---|---|---|---|---|---|---|
| View events feed, calendar, map, opening hours | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| View any cohort timetable | ✅ (Q7) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Set own course, get personal timetable | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Join clubs, get reminders and clash alerts | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Submit event request | ✅ verified (Q8) | ❓ Q6 | 🔸 own club | ✅ | ❓ | ❓ | ✅ |
| Approve / reject / publish events | ❌ | ❌ | ❌ | ✅ (not own requests? Q19) | ❌ | ❌ | ✅ |
| Edit club page | ❌ | ❌ | 🔸 own club | ❓ Q18 | ❌ | ❌ | ✅ |
| Change timetable sessions | ❌ | ❌ | ❌ | ❌ | 🔸 own cohort | ❌ | ✅ |
| Post facrep updates | ❌ | ❌ | ❌ | ❌ | ❌ | 🔸 own faculty | ❓ |
| Use community chat | ❓ Q39 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Moderate chat | ❌ | ❌ | ❓ in club channel | ❓ | ❌ | ❌ | ✅ |
| Edit opening hours / map points | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (+ venue owner? Q44) |
| Assign roles, suspend accounts | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |

Design principle: **roles are additive and scoped.** One person can be Student + CR (Year 2 CS) + President (Robotics Club). Permission checks combine "has role" with "the role's scope matches the target".

### 2.4 State machines to define in the UML deliverable

**Event request**
`Draft → Submitted → Under Review → {Changes Requested → Submitted} | Rejected | Approved → Published → {Updated (→ Under Review if major)} → Completed | Cancelled`
Edge cases: edits after reminders were sent; cancelling after people RSVP'd; two marketing reviewers acting at once; a visitor submitter whose email never verifies; a past event that was never approved (auto-expire).

**Timetable session change**
`Scheduled → {Cancelled | Moved (time/room) | Replaced} → (Amended again) → Past`
Edge cases: CR and VCR edit at the same moment (last write wins vs locking); a change inside the 1-hour window; a change to a recurring session (this week only, or all weeks); undo of a mistaken cancellation; the base timetable is re-uploaded after manual changes.

**Club membership**
`Not member → {Member | Pending (if approval needed)} → Left / Removed`
Edge cases: the president leaves the club; the club is deactivated; a member is removed for misconduct.

**Account and role**
`Unverified → Active → {Suspended ↔ Active} → Graduated / Deactivated → Deleted`
Role: `Assigned (scope, expiry) → Active → Expired / Revoked / Handed over`
Edge cases: a graduating president with pending event requests; a CR who changes cohort; a shared club login (the brief's "assigned credentials") vs personal accounts.

**Community post**
`Posted → {Reported → Hidden / Restored} → Deleted (by author or moderator)`

### 2.5 Technical feasibility notes

| Feature | Feasibility for a student team | Note |
|---|---|---|
| Timetable + CR changes | High | Core CRUD. The hard part is the data model (sessions, recurrence, groups, exceptions) |
| Event workflow | High | A clean state machine and a good UML showcase |
| Email reminders | Medium | Needs a scheduler (cron/queue) and an email provider (free tiers exist); preferences multiply the cases |
| Clash detection (classes) | Medium | Interval-overlap check; recurrence and exceptions add complexity |
| Clash with assignments | Low (v1) | No assignment data; Moodle/LMS integration is unlikely in scope |
| Static clickable map + points of interest | High | SVG or Leaflet with a custom image overlay |
| Walking directions | Medium–Low | Pre-drawn paths between key points are feasible; a real routing graph is a project in itself; linking out to Google Maps is cheapest |
| Live event locations | Medium | Really just "events happening now, pinned at their venue"; truly live tracking is out of scope |
| Community chat (real-time) | Low–Medium | WebSockets plus moderation plus abuse handling. A threaded "socials" post board is much cheaper |
| Camera navigation | Very low | AR plus indoor positioning; keep as a vision item |
| Stack (from brainstorm) | — | HTML/CSS → React, MongoDB, i.e. MERN (Node/Express backend). Relational data such as timetables and roles also fits PostgreSQL well (Q49) |

### 2.6 How the deliverables should be structured (proposal)

**A. Polished project brief** (`docs/polished-brief.md`, exportable to PDF/slides)
1. Problem & evidence (student pain points) · 2. Vision & name · 3. Personas · 4. Feature set by phase · 5. Roles & permissions summary · 6. Key use cases / user stories · 7. Scope, assumptions, risks · 8. Tech approach (brief) · 9. Team & timeline

**B. UML user workflows** (`docs/uml-user-workflows.md`)
- **Use case diagram**: all actors, with inheritance (Student ← Club President, CR/VCR, etc.) and include/extend relationships.
- **Activity diagrams with swimlanes** (one per key flow): onboarding & course selection; event request → approval → publish → reminder; CR/VCR timetable change → notifications; clash alert; visitor checks opening hours / map; chat report → moderation; role assignment / handover.
- **State machine diagrams**: event, timetable session, account/role (from 2.4).
- **Permission/validation tables** next to each flow (inputs, validation rules, who can act, error paths).
- Format proposal: **Mermaid** (renders on GitHub; version-controlled). Q51.

**C. UI prototypes** (`docs/ui-prototypes/`)
Proposed screens: Landing/visitor home · Login/register · Onboarding (choose course/group/clubs) · Dashboard "Today" · Timetable week view (+ change banner) · CR/VCR edit session · Feed & event detail · Event request form · Marketing review queue · Club directory & club page · Campus map + place panel · Opening hours · Notification settings · Community/socials · Admin role management.
Format options in Q52.

---

## Part 3: Repository housekeeping found during review

1. `.claude/agents/qa-expert.md` and `documentation-engineer.md` begin with a **"Shift & Spectrum project note"** copied from another project. It mentions three.js, `docs/decisions/` and tickets, and tells the agent to "work autonomously, do not stop to ask". That contradicts this repo's CLAUDE.md rule to clarify first. Recommend removing the note or rewriting it for CampusHub.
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
23. **Urgent notifications** for same-day class changes: email + in-app, or also SMS/push? *Suggest: v1 email + in-app banner; push later.* **Answer:** in-app banner stays v1; email for urgent changes moves to v1.1; push stays later.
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
39. **Community chat — what is it?** (a) real-time chat rooms (WhatsApp/Discord style), (b) a social feed of posts with comments, or (c) per-club discussion boards? What is the "nightvault socials tab" reference? Please describe or share a screenshot. *Default: (b) post feed, v1.1.* **Answer:** reference is the Night Vault social feed (https://www.night-vault.com/social/feed). [ASSUMPTION] I could not load its contents (the page rendered only a title), so keep (b) post feed, v1.1, until Dhruv describes or screenshots it.
40. **Chat moderation:** who moderates (admin only, or club presidents in their spaces)? Anonymous posting allowed? *Default: admin + club presidents in their own spaces; no anonymity.*
41. **Walking directions scope:** (a) straight-line/landmark guidance on a custom map, (b) pre-drawn routes between buildings, (c) a "Open in Google Maps" link-out, (d) a full routing graph? *Default: custom map for browsing + (c) for directions in v1; (b) later.*
42. **Map indoor detail:** building-level only, or room/floor level inside buildings? *Default: building-level with a room → building lookup ("LT3 is in Building X, 1st floor").* **Answer:** no indoor detail and no building/classroom photos for now, because there is currently no way to get pictures or data of buildings and classrooms. [ASSUMPTION] The map shows only the points Dhruv can place by hand; the room → building lookup covers only rooms Dhruv supplies, and photos can be added later.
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
