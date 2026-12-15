# CLAUDE.md

## Start Here (Every Session)
1. Run `git pull` to get the latest changes.
2. Read `docs/STATUS.md` first. It says where the project is, what was decided and what to do next.
3. Before you finish, update `docs/STATUS.md` (date, your name, what you did, what's next, new blockers) and include it in your commit.

## Project Overview
We are building **CampusHub** (placeholder name), a centralized university web platform to help students navigate campus life, schedules, and opportunities in one place.

Core Version 1 areas include:
- **Timetables & Replacement Classes:** Course/cohort timetables, with replacement class updates managed by CRs and VCRs.
- **Clubs:** Club discovery, joining clubs, and dedicated club pages.
- **Events & News Feed:** Marketing-approved official events, presented in a recent-first news-style feed with upcoming event countdowns.
- **Notifications & Clash Alerts:** Customizable email reminders before events, plus automatic clash alerts when events from joined clubs overlap with classes (assignment clashes come later).
- **Planner & Community (v1.1):** A customizable revision/class planner and a community socials feed. Not in v1.
- **Schedules & Campus Map:** Opening hours (such as Badshaah and the cafeteria) and an interactive map with walking directions, live event locations, and points of interest (buildings, vending machines, classrooms, water dispensers).
- **Facrep Updates:** Updates posted by faculty representatives with a visible trail of actions/statements.

Future/planned ideas include deeper event-to-assignment/class links, transport/bus schedules, and camera-based walking navigation.

## Roles & Access
- **Visitor (no login):** Browse events, class timetables (after selecting a class), opening hours, and the map. Visitors cannot submit events.
- **Student:** View own and other cohorts' timetables, pick clubs, receive reminders/clash alerts, use planner/chat/map.
- **Club President:** Manage their club's page and submit club event requests.
- **Facrep:** Post faculty updates and submit club-less events.
- **Student Union (president, VP, treasurer, secretary):** Submit union events; only the president and VP approve club-less events.
- **Marketing Team (Club PRO):** Approve their own club's events and edit their club's page and posts. May approve their own submissions (audit-logged).
- **CR / VCR:** Update replacement classes and cancellations for their own cohort. Cannot submit events.
- **Admin:** Manage all accounts and content.

## Documentation Structure
Keep project documentation organized under `docs/`:
- `docs/STATUS.md` — Current progress and next steps. Read first, update last.
- `docs/project-brief.txt` (or `.md`) — Source project brief.
- `docs/project-brainstorming.txt` — Original brainstorm notes.
- `docs/analysis/01-discovery-and-questions.md` — Analysis, decisions and the numbered Q&A.
- `docs/polished-brief.md` — Finalized, presentation-ready project brief.
- `docs/uml-user-workflows.md` — User workflows covering actions, validations, and permissions per role.
- `docs/ui-prototypes/` — Screen wireframes, layout descriptions, or low-fidelity UI prototypes.

## Working Agreement (Read Carefully)
1. **No custom skills or sub-agents are installed yet:** Rely on thorough analysis, clear structure, and explicit assumptions.
2. **Analysis & Clarification First:** When asked to review or start documentation, first examine the brief as a **student user** and as a **software requirements / developer specialist**. Surface missing needs, edge cases, role conflicts, and scope risks, then ask **numbered, grouped clarifying questions** on new ideas, ambiguities, and design choices.
3. **Do Not Finalize Prematurely:** Do not write final versions of the polished brief, UML workflows, or UI prototypes until the user answers the clarifying questions—unless explicitly asked for a rough draft.
4. **Mark Assumptions Explicitly:** Whenever an assumption is necessary to keep moving, label it clearly as `[ASSUMPTION]` rather than stating it as confirmed fact.
  
