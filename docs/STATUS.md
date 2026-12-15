# Project Status: read this first

**Last updated:** 2026-12-15 by Zakiyyah (with Claude)
**Stage:** Requirements & planning. No code yet.

## Where we are

- Source brief: [project-brief.txt](project-brief.txt)
- First analysis pass is done: [analysis/01-discovery-and-questions.md](analysis/01-discovery-and-questions.md)
- That file's Part 4 holds 54 numbered questions, split into sections A to E.

| Section | Topic | State |
|---|---|---|
| A (Q1–14) | Must-clarify blockers | Answered. All follow-ups resolved. |
| B (Q15–21) | Roles & permissions | Answered. Q21 confirmed. |
| C (Q22–35) | New feature ideas | Answered (suggestions kept except Q23, Q29, Q32) |
| D (Q36–47) | UX & workflow choices | Answered (defaults kept; Q39 pending a description, Q42 changed) |
| E (Q48–54) | Deliverables & process | Answered; Q50, Q52, Q53 are [ASSUMPTION] defaults |

Decisions that differ from the original defaults:
- **Q4:** each club's PRO approves that club's events. Club-less events are approved by the Student Union president or vice president (SU is its own role; the treasurer and secretary cannot approve). Admin can approve any event.
- **Q9:** university student email, verified. Programme, year and class are self-declared. Student-only platform; staff are out of scope for now.
- **Q14:** deleted facrep posts are kept hidden (owner + admin can see them); the trail is a public log of actions and achievements, without deleted posts.
- **Q6/Q8:** visitors, ordinary students and CR/VCR cannot submit events. Facreps can (club-less events). Presidents/PROs and the Student Union submit theirs. Q8's visitor flow is dropped (already reflected in EVT-2 and CLAUDE.md).
- **Q19:** marketing may approve their own submissions; every self-approval is audit-logged for admin.
- **Q7:** class timetables are public; visitors can view one after selecting a class.
- **Q18:** marketing can edit their own club's page and posts directly.
- **Demo:** no separate demo mode. The v1 release is a closed test (not a public launch). Roni and people they allow can test it, until the team decides on further development. Testers are the GitHub contributors Roni allows on the repo. v1 is hosted as one private copy (e.g. a password-protected link) that contributors open. No public hosting is needed. [ASSUMPTION] Contributors get the link and login from Roni; no in-app invite system for v1. [ASSUMPTION] v1 launches with only the timetables Roni already has (their own class plus a few others), so other cohorts will be empty until loaded.
- **Q23:** same-day class changes: in-app banner is v1; urgent email is v1.1; push is later.
- **Q29:** in-app notification inbox is v1; email summary/digest is v1.1.
- **Q32:** extra map layers (toilets, lifts, prayer rooms, ATMs etc.) are later. v1 keeps only buildings, vending machines, classrooms and water dispensers.
- **Rest of C:** [ASSUMPTION] all other items follow my suggestions (v1: Q22, Q25, Q26, Q33, Q34; v1.1: Q24, Q27, Q28, Q30, Q31; later: Q35). Roni to correct if wrong.
- **Q39:** confirmed from a Night Vault screenshot: Reddit-style post feed in communities, with votes, comments, save, search and a recent-posts panel. v1.1.
- **Q42:** no indoor detail or building/classroom photos for now, since there is no source for that data. Map shows only hand-placed points; room lookup covers only rooms Roni supplies.
- **Q40:** confirmed no anonymity, even though Night Vault posts as "Anon". Admin and club presidents moderate.
- **Rest of D:** defaults kept (feed by start time plus "Latest updates" strip; joined clubs + RSVPs, 24 h; per-category toggles; admin + presidents moderate, no anonymity; custom map + Google Maps link-out; pin events at venue; admin-only opening hours; personal planner v1.1; English only; responsive web, PWA later).
- **Q48:** no deadline, no tasks assigned to individuals. For now the team is only writing documentation.
- **Q49:** stack confirmed: React + Node/Express + PostgreSQL (chosen over MongoDB because the data is relational and clash checks are time-overlap queries).
- **Q51:** no lecturer; docs are for the team's own understanding. [ASSUMPTION] Mermaid (use case, activity, state).
- **Q54:** done. Brief name fixed, CLAUDE.md roles updated, brainstorm moved to `docs/project-brainstorming.txt`. The `.claude/agents` files are not in this repo, so nothing to fix here.
- **Rest of E:** [ASSUMPTION] defaults kept: accept the v1/v1.1/later phasing (Q50), clickable low-fi HTML prototypes (Q52), Markdown brief exported to PDF (Q53).
- **Review decisions (2026-12-15):** urgent banner window is 24 h everywhere; a club with no PRO has its events approved by admin; clash alerts cover events from joined clubs only (plus RSVPs in v1.1); facrep trail is a hybrid (posts add entries automatically, facrep-submitted achievements need admin confirmation; [ASSUMPTION] no report button in v1); all 7 open points in the UML doc keep their defaults; "Dhruv" in the docs is Roni (the repo owner), now renamed throughout.
- **Q21:** no automatic role expiry. Users are prompted each academic year to update programme, year, class and clubs. If they lapse or change, elevated roles (CR/VCR, president, PRO, facrep) end and admin must assign them again.

## What's next

1. Brief, analysis and UML reviewed and corrected (2026-12-15); all 7 UML open points confirmed.
2. Decide whether to write a formal SRS (none exists; the docs are for the team's own use).
3. Write `ui-prototypes/` (clickable low-fi HTML, screen list in analysis 2.6 C).

## Open blockers

- None from sections A and B.

## How to keep this file useful

Whoever stops working updates this file in the same commit as their changes: the date, who you are, what you finished, what's next, and any new blockers. Keep it short.
