# CampusHub: UML User Workflows

**Last updated:** 15 December 2026 · **Scope:** Version 1 (v1.1 items are marked) · **Format:** Mermaid (renders on GitHub) · Written for the team's own understanding; there is no lecturer requirement.

Sources: [polished-brief.md](polished-brief.md) and [analysis/01-discovery-and-questions.md](analysis/01-discovery-and-questions.md) (requirement IDs such as TT-3 point to section 2.1). Anything not confirmed is marked `[ASSUMPTION]`.

**Contents**
1. Use case diagram
2. Workflows (activity diagrams + validation and permission tables)
   - W1 Registration and onboarding
   - W2 Event request, approval and publish
   - W3 Edit an approved event
   - W4 CR/VCR timetable change
   - W5 Clash alert
   - W6 Visitor checks opening hours and the map
   - W7 Role assignment, handover and yearly lapse
   - W8 Facrep post and public trail
   - W9 Join a club
   - W10 Admin: import timetable and edit content
3. State machines
4. Open points

---

## 1. Use case diagram

Every elevated role sits on a student account, so each one inherits what a Student can do. Admin can act as any role.

```mermaid
flowchart LR
    V([Visitor])
    S([Student])
    P([Club President])
    M([Marketing / Club PRO])
    C([CR / VCR])
    F([Facrep])
    SU([SU officer])
    SUA([SU president / VP])
    A([Admin])

    S -.is a.-> V
    P -.is a.-> S
    M -.is a.-> S
    C -.is a.-> S
    F -.is a.-> S
    SU -.is a.-> S
    SUA -.is a.-> SU
    A -.can act as any.-> S

    subgraph PUBLIC[Public, no login]
        U1(Browse events feed)
        U2(View class timetable after selecting a class)
        U3(Check opening hours)
        U4(Use campus map and search)
    end

    subgraph STUDENT[Student]
        U5(Register and verify email)
        U6(Set programme, year, class)
        U7(Join or leave a club)
        U8(Receive reminders, clash alerts, inbox)
        U9(Manage notification toggles)
    end

    subgraph CLUBS[Club roles]
        U10(Edit club page and posts)
        U11(Submit club event)
        U12(Approve own club's events)
    end

    subgraph TT[Timetable]
        U13(Replace, cancel or move a session)
    end

    subgraph FAC[Facrep and union]
        U14(Post faculty update)
        U15(Submit club-less event)
        U16(Submit union event)
        U17(Approve club-less events)
    end

    subgraph ADMIN[Admin]
        U18(Assign and revoke roles)
        U19(Import base timetable)
        U20(Edit hours, map points, term calendar)
        U21(Approve any event)
        U22(Read audit log)
    end

    V --- U1 & U2 & U3 & U4
    S --- U5 & U6 & U7 & U8 & U9
    P --- U10 & U11
    M --- U10 & U12
    C --- U13
    F --- U14 & U15
    SU --- U16
    SUA --- U17
    A --- U18 & U19 & U20 & U21 & U22
```

**Include / extend notes**
- *Submit any event* **includes** *Validate required fields* and **extends to** *Notify reviewer*.
- *Approve event* **extends to** *Write audit log entry* when the approver is also the submitter (self-approval).
- *Replace, cancel or move a session* **includes** *Record change history* and **extends to** *Show urgent banner* when the session is within 24 hours.
- *Publish event* **includes** *Run clash check* for users who joined that club.

---

## 2. Workflows

### W1. Registration and onboarding (AUTH-1, AUTH-2, TT-1)

```mermaid
flowchart TD
    subgraph User
        a1([Open sign-up]) --> a2[Enter university student email and password]
        a5[Click link in email]
        a8[Pick programme, year, class]
        a9[Optionally pick clubs]
    end
    subgraph System
        b1{Email on the student domain?}
        b2[Send verification link]
        b3[Mark account Active]
        b4[Show error: use your student email]
        b5[Load Today / Next up and week view]
        b6{Link valid and not expired?}
        b7[Offer to resend link]
    end
    a2 --> b1
    b1 -- no --> b4 --> a2
    b1 -- yes --> b2 --> a5 --> b6
    b6 -- no --> b7 --> b2
    b6 -- yes --> b3 --> a8 --> a9 --> b5
```

| Step | Validation | Notes |
|---|---|---|
| Email | Must be on the university student domain; unique | `[ASSUMPTION]` the exact domain is configured by admin |
| Password | Minimum length; stored hashed | Reset flow by email (AUTH-2) |
| Verification | Link expires; account stays Unverified until used | Unverified users cannot log in |
| Programme, year, class | Must exist in admin-loaded data | Self-declared, not checked against records. If a cohort has no timetable yet, show "not loaded yet" |

### W2. Event request, approval and publish (EVT-1 to EVT-5, NOTIF-1)

```mermaid
flowchart TD
    subgraph Submitter[Submitter: president, PRO, SU officer, facrep]
        s1([Start event request]) --> s2[Fill title, organiser, date/time, venue, description, category, optional poster]
        s2 --> s3[Submit]
        s9[Edit and resubmit]
    end
    subgraph System
        y1{Required fields valid and venue linked to a map point?}
        y2{Event type}
        y3[Status: Submitted, notify reviewer]
        y6[Publish: add to feed, calendar and map pin when live]
        y7[Run clash check for affected members]
        y8[Schedule reminder emails]
        y9[Write audit log entry for self-approval]
        y10{Submitter is the reviewer?}
    end
    subgraph Reviewer[Reviewer: club PRO, SU president/VP, or admin]
        r1[Open review queue]
        r2{Decision}
    end
    s3 --> y1
    y1 -- no --> s2
    y1 -- yes --> y2
    y2 -- Club event --> y3
    y2 -- Union or club-less --> y3
    y3 --> r1 --> r2
    r2 -- Request changes --> s9 --> s3
    r2 -- Reject with reason --> z1([Rejected, submitter notified])
    r2 -- Approve --> y10
    y10 -- yes --> y9 --> y6
    y10 -- no --> y6
    y6 --> y7 --> y8 --> z2([Published])
```

**Routing rules**

| Event type | Submitted by | Reviewer |
|---|---|---|
| Club event | Club president or PRO | That club's PRO (admin can also review; admin reviews if the club has no PRO) |
| Union event | SU officer | SU president or VP (admin can also review) |
| Club-less event | Facrep or SU | SU president or VP (admin can also review) |

**Validation and errors**

| Rule | Error path |
|---|---|
| Title, organiser, start/end, venue, description, category required; end after start | Inline field errors, nothing saved as submitted |
| Submitter's scope must match the club (president/PRO of that club only) | 403, "you can't submit for this club" |
| Reject needs a written reason; Request changes needs a comment | Reviewer cannot submit empty |
| Two reviewers act at once | First decision wins; the second sees "already decided" |
| Submitter's elevated role lapses while pending | `[ASSUMPTION]` request stays in the queue and the reviewer sees a warning; admin can reassign it |
| Event date passes while still pending | `[ASSUMPTION]` auto-expires to Rejected (expired) |
| Self-approval (PRO or SU president/VP approving their own request) | Allowed, written to the audit log |

### W3. Edit an approved event (EVT-6)

```mermaid
flowchart TD
    e1([Submitter opens a published event]) --> e2[Edit fields or cancel]
    e2 --> e3{Date, time, venue changed, or cancelling?}
    e3 -- no, typo or description --> e4[Save, stays Published]
    e3 -- yes --> e5[Back to Under Review, old version stays visible with a note]
    e5 --> e6[Reviewer decides, as in W2]
    e6 -- approved --> e7[Publish new details, notify attendees, rerun clash check, reschedule reminders]
    e6 -- rejected --> e8[Keep old details, notify submitter]
    e2 -- cancel event --> e9[Mark Cancelled, notify members, remove map pin, cancel reminders]
```

`[ASSUMPTION]` Cancelling goes straight to Cancelled and notifies attendees, without a second review, since it only removes content. The brief says cancellation returns to review; confirm which the team wants.

### W4. CR/VCR timetable change (TT-3 to TT-5)

```mermaid
flowchart TD
    subgraph CR[CR / VCR]
        c1([Open own cohort's timetable]) --> c2[Pick session]
        c2 --> c3[Choose Cancel, Move time or room, or Replace]
        c3 --> c4[Enter new details and optional reason]
        c4 --> c5[Confirm]
    end
    subgraph System
        t1{Cohort of the session is the CR's own?}
        t2{New details valid and no room or time conflict?}
        t3[Save change with who, when, old value, new value, reason]
        t4{Session within next 24 h?}
        t5[Show urgent in-app banner to cohort]
        t6[Add to notification inbox of cohort]
        t7[Update week view and mark Official, updated just now]
        t8[Rerun clash check for affected events]
    end
    c5 --> t1
    t1 -- no --> x1([403: not your cohort])
    t1 -- yes --> t2
    t2 -- no --> c4
    t2 -- yes --> t3 --> t4
    t4 -- yes --> t5 --> t6
    t4 -- no --> t6
    t6 --> t7 --> t8 --> z([Done])
```

| Rule | Detail |
|---|---|
| Scope | CR/VCR may edit only the cohort they were assigned (server-checked on every write) |
| Recurring session | The CR chooses "this week only" or "all weeks" `[ASSUMPTION]` default is this week only |
| Same-time edits by CR and VCR | `[ASSUMPTION]` last write wins; both are recorded in the history |
| Mistake | A change can be undone; the undo is itself recorded |
| Base timetable re-imported by admin | `[ASSUMPTION]` manual changes are kept and flagged for admin review |
| Urgent email | v1.1; v1 uses the in-app banner and inbox only |

### W5. Clash alert (NOTIF-3)

```mermaid
flowchart TD
    k1([Trigger: event published or updated, or class changed]) --> k2[For each user who joined the club or follows the event]
    k2 --> k3{Event time overlaps a class in the user's timetable?}
    k3 -- no --> k9([No alert])
    k3 -- yes --> k4{Class cancelled or moved away?}
    k4 -- yes --> k9
    k4 -- no --> k5{User has clash alerts turned on?}
    k5 -- no --> k9
    k5 -- yes --> k6[Create inbox alert: event X overlaps class Y]
    k6 --> k7[User opens it and sees both items side by side]
```

Classes only in v1. Assignment clashes are later. A later change to the class or the event reruns the check, and a resolved clash removes its alert.

### W6. Visitor checks opening hours and the map (HRS-1, MAP-1 to MAP-3, TT-2)

```mermaid
flowchart TD
    v1([Visitor opens site, no login]) --> v2{What do they want?}
    v2 -- Opening hours --> v3[Open Schedules]
    v3 --> v4[See Open now or Closes in N min, with last updated]
    v2 -- Find a place --> v5[Search or tap map point]
    v5 --> v6[Place panel: name, hours, events there today]
    v6 --> v7[Open in Google Maps for directions]
    v2 -- Timetable --> v8[Select programme, year, class]
    v8 --> v9{Timetable loaded?}
    v9 -- yes --> v10[Show read-only week view with Official badge]
    v9 -- no --> v11[Show: this class is not loaded yet]
    v2 -- Event --> v12[Browse feed, no submit button]
```

Visitors cannot submit events, join clubs or get reminders. A prompt to log in appears when they try.

### W7. Role assignment, handover and yearly lapse (AUTH-3 to AUTH-5)

```mermaid
flowchart TD
    subgraph Admin
        d1([Open user]) --> d2[Choose role and scope: cohort, club or faculty]
        d2 --> d3[Confirm]
        d8[Reassign the role]
    end
    subgraph System
        g1{User is an Active, verified student?}
        g2{Scope exists?}
        g3[Assign role and write audit log]
        g4[Notify user]
        h1([New academic year: prompt user to update programme, year, class, clubs])
        h2{Details still match the role's scope?}
        h3[Role stays Active]
        h4[Role Ended automatically, audit log, notify user and admin]
    end
    d3 --> g1
    g1 -- no --> e1([Error: cannot assign])
    g1 -- yes --> g2
    g2 -- no --> e2([Error: unknown scope])
    g2 -- yes --> g3 --> g4
    h1 --> h2
    h2 -- yes --> h3
    h2 -- no or no response --> h4 --> d8 --> d3
```

Handover (for example a graduating president) is the same flow: admin revokes the old holder and assigns the new one, because roles sit on personal accounts and never on shared club logins. Pending event requests from a revoked holder stay in the queue (see W2).

### W8. Facrep post and public trail (FAC-1, FAC-3)

```mermaid
flowchart TD
    f1([Facrep opens Updates]) --> f2[Write update, choose faculty]
    f2 --> f3{Faculty is the facrep's own?}
    f3 -- no --> f4([403])
    f3 -- yes --> f5[Publish]
    f5 --> f6[Visible to all logged-in students, filterable by faculty]
    f5 --> f7[Add entry to public trail automatically]
    f2 --> fa[Facrep submits an achievement entry]
    fa --> fb[Pending: admin confirms or rejects]
    fb -- confirmed --> f7
    f6 --> f8{Later action}
    f8 -- Edit --> f9[Save new version, history kept]
    f8 -- Delete --> f10[Hide post: visible to owner and admin only]
    f10 --> f11[Removed from public feed and trail]
```

### W9. Join a club (CLUB-2)

```mermaid
flowchart TD
    j1([Student opens club page]) --> j2[Tap Join]
    j2 --> j3{Club requires approval?}
    j3 -- no --> j4[Member immediately; its events now feed reminders and clash alerts]
    j3 -- yes --> j5[Status Pending; president notified]
    j5 --> j6{President decision}
    j6 -- accept --> j4
    j6 -- decline --> j7[Student notified; may ask again later]
    j4 --> j8[Student can Leave at any time]
```

### W10. Admin: import timetable and edit content (TT-6, TT-8, HRS-2)

```mermaid
flowchart TD
    m1([Admin uploads timetable spreadsheet]) --> m2[Validate columns, times, rooms, class names]
    m2 --> m3{Errors?}
    m3 -- yes --> m4[Show row-level error report, nothing imported]
    m4 --> m1
    m3 -- no --> m5[Preview: new, changed, removed sessions]
    m5 --> m6{Confirm import?}
    m6 -- no --> m1
    m6 -- yes --> m7[Import, stamp Official and last updated, write audit log]
    m7 --> m8[Flag manual CR changes that now conflict]
```

Opening hours, map points and the term calendar are edited in simple forms, by admin only. Each save stamps "last updated" and writes an audit log entry.

---

## 3. State machines

### 3.1 Event request

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted: submit
    Submitted --> UnderReview: reviewer opens
    UnderReview --> ChangesRequested: request changes
    ChangesRequested --> Submitted: resubmit
    UnderReview --> Rejected: reject with reason
    UnderReview --> Approved: approve (self-approval is audit-logged)
    Approved --> Published
    Published --> UnderReview: date, time or venue changed
    Published --> Published: typo or description edit
    Published --> Cancelled: cancel
    Published --> Completed: end time passes
    Submitted --> Expired: event date passes unapproved
    Rejected --> [*]
    Completed --> [*]
    Cancelled --> [*]
    Expired --> [*]
```

### 3.2 Timetable session

```mermaid
stateDiagram-v2
    [*] --> Scheduled
    Scheduled --> Cancelled: CR cancels
    Scheduled --> Moved: time or room changed
    Scheduled --> Replaced: replacement class
    Moved --> Amended: edited again
    Replaced --> Amended: edited again
    Cancelled --> Scheduled: undo
    Moved --> Scheduled: undo
    Replaced --> Scheduled: undo
    Amended --> Past
    Scheduled --> Past
    Cancelled --> Past
    Moved --> Past
    Replaced --> Past
    Past --> [*]
```

### 3.3 Account and role

```mermaid
stateDiagram-v2
    state "Account" as Acc {
        [*] --> Unverified
        Unverified --> Active: verify email
        Active --> Suspended: admin suspends
        Suspended --> Active: admin restores
        Active --> Graduated
        Active --> Deactivated
        Graduated --> Deleted
        Deactivated --> Deleted
    }
    state "Elevated role" as Role {
        [*] --> Assigned: admin assigns with scope
        Assigned --> RoleActive
        RoleActive --> Ended: user lapsed or changed at yearly prompt
        RoleActive --> Revoked: admin revokes
        RoleActive --> HandedOver: admin hands over
        Ended --> Assigned: admin reassigns
        Revoked --> Assigned: admin reassigns
    }
```

### 3.4 Club membership

```mermaid
stateDiagram-v2
    [*] --> NotMember
    NotMember --> Member: join (open club)
    NotMember --> Pending: join (approval required)
    Pending --> Member: president accepts
    Pending --> NotMember: declined or withdrawn
    Member --> Left: leaves
    Member --> Removed: removed by president or admin
    Left --> NotMember
    Removed --> NotMember
```

### 3.5 Facrep post

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Published
    Published --> Published: edited (new version)
    Published --> DeletedHidden: owner deletes
    DeletedHidden --> [*]: kept, visible to owner and admin only
```

### 3.6 Community post (v1.1)

```mermaid
stateDiagram-v2
    [*] --> Posted
    Posted --> Reported: user reports
    Reported --> Hidden: moderator hides
    Reported --> Posted: moderator dismisses
    Hidden --> Posted: moderator restores
    Posted --> Deleted: author or moderator deletes
    Hidden --> Deleted
    Deleted --> [*]
```

---

## 4. Open points for the team

These came up while drawing the flows. **All 7 defaults confirmed on 2026-12-15.**

1. **Cancelling a published event (W3).** Default here: cancel immediately and notify. The brief says cancellation goes back to review. Which one?
2. **Pending request when the submitter's role lapses (W2).** Default: stays in the queue with a warning. OK?
3. **Recurring session changes (W4).** Default: "this week only" unless the CR picks "all weeks".
4. **CR and VCR editing at the same time (W4).** Default: last write wins, both recorded.
5. **Re-importing the base timetable (W10).** Default: manual CR changes are kept and flagged for admin.
6. **Unapproved event whose date passes (W2).** Default: auto-expires.
7. **Pending club join requests (W9).** Default: a declined student can ask again later.

Next deliverable: low-fidelity prototypes in `docs/ui-prototypes/`.
