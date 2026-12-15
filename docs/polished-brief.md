# CampusHub: Project Brief

**Working name:** CampusHub (placeholder, open to change) · **Campus:** University of Mauritius · **Status:** requirements and planning, no code yet · **Last updated:** 14 December 2026

> One website for the things students currently hunt for across posters, WhatsApp chats and PDFs: timetables, replacement classes, clubs, events, opening hours and the campus map.

---

## 1. The problem

Students waste time finding basic campus information in many different places.

- **Timetables and changes** live in PDFs and class group chats. When a lecturer moves or cancels a class, the CR or VCR relays it by message, and students who miss the message turn up at the wrong room or at a cancelled class.
- **Events** are advertised by posters and chats. Students miss events, and clubs and organisers have no single approved place to publish.
- **Opening hours** (Badshaah, the cafeteria and similar places) are passed around by word of mouth and go out of date.
- **Finding places** on campus is hard for first-years and visitors. Nothing shows where a building, vending machine or water dispenser is.
- **Faculty representatives** have no visible record of what they have said or done on students' behalf.

## 2. Vision

A single, trusted place where a student picks their programme, year, class and clubs once, and their timetable, relevant events, reminders and clash alerts appear straight away.

**Principles**
1. **Trusted data.** Official content is marked "Official" and shows when it was last updated.
2. **Roles with limits.** Powers belong to named roles with a clear scope (a CR changes only their own cohort's timetable). Important actions are logged.
3. **Start small.** A first release that does the core well, then grow.

## 3. Who it is for

| Persona | Worst moment the hub fixes |
|---|---|
| **First-year, week 1** | "Where is LT2? Class starts in 6 minutes." The Today / Next up card and the map answer this. |
| **Commuter** | Travels an hour for a class cancelled that morning. Cancellations and room changes show as an urgent in-app banner. |
| **Club member** | Misses a club event because the poster was only in a chat. Club events reach them in the feed and by email reminder. |
| **Club president / PRO** | Event approval is slow and unclear. They get a defined submission and approval flow with statuses. |
| **CR / VCR** | Class changes mean messaging 60 classmates. They post the change once, and the cohort sees it with a record of who changed what. |
| **Facrep** | Their statements and actions are not visible. They get posting rights and a public trail of actions and achievements. |
| **Visitor** | "Is the cafeteria open? Where is the admin block?" Opening hours, public timetables and the map need no login. |

## 4. What we are building

### Version 1: closed private test

v1 is a **closed test**, not a public launch. Roni and the GitHub contributors they allow use one private, password-protected copy. v1 launches with only the timetables the team already has, so other cohorts are empty until loaded.

| Area | v1 includes |
|---|---|
| **Accounts** | Register with a verified university student email. Programme, year and class are self-declared. A yearly prompt asks users to update their details. |
| **Timetables** | Class timetables by programme, year and class, public to view. CR/VCR post replacements, cancellations and room changes for their own cohort, each with a visible change record. A "Today / Next up" card shows the next class, room and walking time. An admin-managed term calendar shows semesters, teaching weeks, holidays and exam periods. |
| **Clubs** | Club directory and club pages. Students join instantly (a president can require approval). Presidents and club PROs edit the club page and posts. |
| **Events and feed** | Official events in a feed ordered by start time, with countdowns, plus a "Latest updates" strip. Submission and approval follow section 5. |
| **Notifications** | Email reminders before events from clubs the user joined (default 24 hours before). Per-category on/off toggles. An in-app notification inbox and an urgent in-app banner when a class in the next 24 hours is cancelled or moved. |
| **Clash alerts** | An alert when an event from a club the user joined overlaps a class in their timetable (classes only in v1). |
| **Schedules and map** | Opening hours with exceptions and "open now". A clickable campus map with hand-placed points: buildings, classrooms, vending machines and water dispensers. Directions open in Google Maps. Events happening now are pinned at their venue. |
| **Search and trust** | Basic search across rooms, buildings, clubs and events. "Official" badge and "last updated" on timetable entries, hours and events. |
| **Facrep updates** | Facreps post updates, visible to all logged-in students and filterable by faculty. A public trail logs their actions and achievements: published posts are added automatically, and the facrep can submit an achievement entry that shows only after an admin confirms it. Deleted posts stay hidden, visible only to the owner and admin. |

### Version 1.1: first follow-up

- Urgent class-change **email** (v1 uses the in-app banner)
- Email summary / daily digest and quiet hours
- RSVP / "Interested", with optional capacity
- Add-to-calendar export (.ics / Google Calendar)
- Club-only announcements from presidents to members
- Exam timetable
- Offline / low-signal mode (PWA)
- Personal planner that overlays the timetable
- **Community feed**: a Reddit-style post feed organised into communities (for example Off Topic, Exams, Education, and club spaces), with text and image posts, votes, comments, save, search and moderation. Posts show the author's name; **no anonymous posting**.

### Later

Push notifications · extra map layers (toilets, lifts and accessible routes, prayer rooms, ATMs, printers, parking, bus stops, food) · pre-drawn walking routes · indoor and room-level map detail with building photos · freshers / orientation mode · assignment links and assignment clash alerts · bus and transport times · camera-based walking navigation · French language.

### Out of scope for now

Staff accounts (the platform is student-only), a separate demo mode, a public launch, native mobile apps, real-time chat rooms.

## 5. Roles and permissions

Every elevated role sits on a student account and is **scoped** to a club, cohort or faculty. One person can hold several roles.

| Role | What they can do |
|---|---|
| **Visitor** (no login) | Browse events, opening hours, the map, and class timetables after selecting a class. Cannot submit events. |
| **Student** | Set own programme, year and class. View any class timetable. Join clubs. Get reminders, clash alerts and the notification inbox. Use the map and search. Cannot submit events. |
| **Club president** | Edit their club's page and posts. Submit their club's events. |
| **Marketing team (club PRO)** | Approve their own club's events, including ones they submitted themselves (every self-approval is audit-logged). Edit their club's page and posts. |
| **CR / VCR** | Post replacements, cancellations and room changes for their own cohort only. Cannot submit events. |
| **Facrep** | Post faculty updates. Submit club-less events. See their own deleted posts. |
| **Student Union** | Submit union events. The president and vice president approve club-less events; the treasurer and secretary cannot. |
| **Admin** | Manage all accounts and content. Can act as any role. Can approve any event. Edits opening hours, map points and the term calendar. Imports base timetables. Reads the audit log. All admin actions are logged. |

**Event approval at a glance**

| Event type | Submitted by | Approved by |
|---|---|---|
| Club event | President or PRO | That club's PRO (admin can also approve; admin approves if the club has no PRO) |
| Union event | Student Union | SU president or VP (admin can also approve) |
| Club-less event | Facrep or SU | SU president or VP (admin can also approve) |

After approval, a change to **date, time, venue, or a cancellation** goes back to review and notifies attendees. Typo and description edits do not.

**Role lifecycle.** There is no automatic expiry. Each academic year users are prompted to update their programme, year, class and clubs. If they lapse or change, their elevated roles end and an admin must assign them again.

## 6. Key user stories

- As a **student**, I pick my programme, year and class once so my week view loads straight away.
- As a **student**, I see an urgent banner when a class in the next 24 hours is cancelled or moved, so I don't travel for nothing.
- As a **student**, I get an alert when an event I follow overlaps one of my classes.
- As a **visitor**, I check whether the cafeteria is open and find a building on the map without logging in.
- As a **CR**, I post a room change for my cohort once, and the cohort sees who changed it and when.
- As a **club president**, I submit an event and see its status: submitted, approved, rejected with a reason, or changes requested.
- As a **club PRO**, I review and approve my club's events and edit the club page directly.
- As a **facrep**, I post an update and my public trail shows what I have done for students.
- As an **admin**, I assign roles, import the semester timetable and review the audit log.

## 7. Scope, assumptions and risks

**Assumptions** (confirm or correct)
- The platform is for the **University of Mauritius** and uses its student email domain.
- Club event reminder emails stay in v1; only the urgent class-change email moved to v1.1.
- An SU president or VP approving their own submission is treated like marketing self-approval: allowed and audit-logged.
- Contributors receive the private link and login from Roni; there is no in-app invite system.
- The brief's assignment clash alerts are dropped from v1, because there is no assignment data. Student deadlines come later through the planner.

**Risks**

| Risk | Effect | Response |
|---|---|---|
| **Timetable data** is the core and is not all loaded | Other cohorts show empty at launch | v1 launches with the timetables the team has; admin imports a spreadsheet each semester |
| **No building or classroom data or photos** | The map is sparse | Hand-place a small set of points now; photos and indoor detail later |
| **Content goes stale** | Users stop trusting the app | "Official" badge, "last updated" stamps, admin-only edits to hours |
| **Role abuse** (self-approval, wrong cohort edits) | Wrong or unapproved content published | Scoped roles checked on the server, audit log for every self-approval and admin action |
| **Notification fatigue** | Users ignore emails | Per-category toggles in v1; digest and quiet hours in v1.1 |
| **Community moderation** | Abuse in the v1.1 feed | No anonymity; admins and club presidents moderate; report and hide tools built with the feed |
| **Yearly role churn** | Admin workload each year | Yearly prompt ends lapsed roles automatically; admin reassigns |

## 8. Technical approach

- **Front end:** responsive, mobile-first website in React. Low-fidelity prototypes start as plain HTML and CSS.
- **Back end:** Node and Express, with roles and scope checks enforced on the server.
- **Database:** **PostgreSQL**. Timetables, clubs and roles are relational, and clash alerts are time-overlap queries.
- **Map:** a custom clickable map (for example Leaflet with an image overlay or SVG), with directions as a Google Maps link-out.
- **Email:** a transactional email provider with per-category unsubscribe, run by a scheduler for reminders.
- **Hosting (v1):** one private, password-protected copy; no public hosting.
- **Language:** English only. PWA and offline support come later.

## 9. Team and timeline

- There is **no deadline** and no tasks assigned to individuals yet.
- **Now:** documentation only. This brief, then the UML user workflows (`docs/uml-user-workflows.md`) and the low-fidelity UI prototypes (`docs/ui-prototypes/`).
- **Next:** build v1 as a closed test, then decide with the team whether to continue to v1.1.

---

*Detail behind this brief: requirements, permission matrix and state machines are in [analysis/01-discovery-and-questions.md](analysis/01-discovery-and-questions.md).*
