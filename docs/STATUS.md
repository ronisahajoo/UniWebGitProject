# Project Status: read this first

**Last updated:** 2026-12-11 by Dhruv (with Claude)
**Stage:** Requirements & planning. No code yet.

## Where we are

- Source brief: [project-brief.txt](project-brief.txt)
- First analysis pass is done: [analysis/01-discovery-and-questions.md](analysis/01-discovery-and-questions.md)
- That file's Part 4 holds 54 numbered questions, split into sections A to E.

| Section | Topic | State |
|---|---|---|
| A (Q1–14) | Must-clarify blockers | Answered. Q7 and Q14 confirmed. Q6 and Q9 are unmarked, so they need confirming. Q4 has a follow-up. |
| B (Q15–21) | Roles & permissions | Answered. Q21 confirmed. |
| C (Q22–35) | New feature ideas | **Not answered** |
| D (Q36–47) | UX & workflow choices | **Not answered** |
| E (Q48–54) | Deliverables & process | **Not answered** |

Decisions that differ from the original defaults:
- **Q4:** each club's PRO approves that club's events (not one central marketing team).
- **Q14:** deleted facrep posts are kept hidden (owner + admin can see them); the trail is a public log of actions and achievements, without deleted posts.
- **Q6/Q8:** visitors and ordinary students cannot request events. Q8's visitor flow is dropped (EVT-7 and the Visitor role in CLAUDE.md need updating).
- **Q19:** marketing may approve their own submissions; every self-approval is audit-logged for admin.
- **Q7:** class timetables are public; visitors can view one after selecting a class.
- **Q18:** marketing can edit their own club's page and posts directly.
- **Q21:** no automatic role expiry. Users are prompted each academic year to update programme, year, class and clubs. If they lapse or change, elevated roles (CR/VCR, president, PRO, facrep) end and admin must assign them again.

## What's next

1. Resolve the open follow-ups on Q4, Q6 and Q9.
2. Answer sections C, D and E.
3. Update the analysis file (permissions matrix, state machines, requirements) to match the answers.
4. Only then write the deliverables: `polished-brief.md`, `uml-user-workflows.md` and `ui-prototypes/`.

## Open blockers

- Who approves events that don't belong to a club (Q4)?

## How to keep this file useful

Whoever stops working updates this file in the same commit as their changes: the date, who you are, what you finished, what's next, and any new blockers. Keep it short.
