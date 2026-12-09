# UniWebGitProject (CampusHub)

**CampusHub** is a placeholder name for a university student hub: one website for timetables, replacement classes, clubs, events, opening hours, campus navigation and updates. Students currently hunt for these across posters, chats and PDFs.

## Where we are

**Stage: requirements and planning. There is no code yet.**

- The project brief (8 Oct 2026) is in [docs/project-brief.txt](docs/project-brief.txt).
- A first analysis pass is done: student pain points, draft requirements, a role/permission matrix, state machines and a proposed v1 / v1.1 / v2 split. It's in [docs/analysis/01-discovery-and-questions.md](docs/analysis/01-discovery-and-questions.md).
- That file ends with **54 numbered questions** (scope, roles, features, UX choices). We are answering them now. Nothing in the analysis is settled until they're answered. Anything marked `[ASSUMPTION]` is a guess.

## Where we are going

1. Answer the open questions in the analysis file.
2. Write the three deliverables from the brief:
   - `docs/polished-brief.md`: a presentable project brief
   - `docs/uml-user-workflows.md`: UML user workflows, with permissions, validation and actions per role
   - `docs/ui-prototypes/`: low-fidelity UI wireframes
3. Build v1.

## v1 at a glance (draft)

Accounts and roles, course/cohort timetables with replacement-class updates, clubs and club pages, event requests with marketing approval, an events feed with countdowns, email reminders and class clash alerts, opening hours, a clickable campus map, and faculty rep updates. Community chat, the planner, RSVP, offline mode and exam timetables are planned for later. Assignment links, transport times and camera navigation are future ideas.

**Roles:** Visitor, Student, Club President, Marketing Team (Club PRO), CR/VCR, Faculty Rep (proposed), Admin.

**Likely stack** (from the brainstorm, not final): HTML/CSS, then React, with a Node backend and MongoDB.

## Start here, new contributor

1. `git pull`, then read [docs/STATUS.md](docs/STATUS.md). It is the single source for where we are and what to do next.
2. Read [CLAUDE.md](CLAUDE.md) for the project overview, roles and working rules.
3. Read the brief, then the analysis file.
4. Answer or comment on the questions in Part 4 of the analysis file that fall in your area.
5. When you stop, update `docs/STATUS.md` and commit it with your changes.

## Working agreement

- Clarify before finalising: mark guesses as `[ASSUMPTION]` and don't write final documents until the open questions are answered.
- Keep documentation under `docs/`.
