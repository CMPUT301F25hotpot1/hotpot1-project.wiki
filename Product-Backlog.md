<html><head></head><body><h1>Event Lottery System App — Product Backlog (Wiki)</h1>
<p><strong>Course:</strong> CMPUT 301 — Software Engineering<br>
<strong>Project:</strong> Event Lottery System Application<br>
<strong>Last Updated:</strong> 2025‑10‑20<br>
<strong>Owners:</strong> Product Owner (PO): TBD • Tech Lead: TBD • QA Lead: TBD</p>
<hr>
<h2>Page Index</h2>
<ul>
<li>
<p><a href="https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#product-vision">Product Vision</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#release-plan">Release Plan</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#epics">Epics</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#backlog-now--next--later">Backlog (Now → Next → Later)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#acceptance-criteria-samples">Acceptance Criteria Samples</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#initial-data-model">Initial Data Model</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#non-functional-requirements">Non‑Functional Requirements</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#sprint-plan-example">Sprint Plan (Example)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#definitions-dordod">Definitions (DoR/DoD)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#risks--assumptions">Risks &amp; Assumptions</a></p>
</li>
</ul>
<hr>
<h2>Product Vision</h2>
<p>Build a simple, fair, and accessible Android app for high‑demand community events. Instead of first‑come‑first‑serve, entrants join a <strong>waiting list</strong> during a <strong>registration window</strong>; organizers run a <strong>lottery</strong> to invite a <strong>sample</strong> to sign up; admins keep the platform clean and safe.</p>
<hr>
<h2>Release Plan</h2>
<ul>
<li>
<p><strong>Release 1 (MVP):</strong> Entrant discovery, QR → Event Details, join/leave waiting list, organizer create/publish with registration period, simple lottery &amp; invitations, accept/decline, device‑ID loginless identification, Firebase persistence, basic notifications.</p>
</li>
<li>
<p><strong>Release 2:</strong> Organizer dashboards (chosen/cancelled/final), CSV export, mass notifications, posters, entrant profile &amp; history, admin browse/remove content and review notification logs.</p>
</li>
<li>
<p><strong>Release 3 (Optional):</strong> Geo features (join location, geo requirement), event series/recurrence, richer filtering, accessibility polish.</p>
</li>
</ul>
<hr>
<h2>Epics</h2>
<p><strong>E1. Core Platform &amp; Data</strong> — Firebase setup, repositories, security rules, device‑ID identity, notifications plumbing, audit logging.<br>
<strong>E2. Entrant — Discover &amp; Waiting List</strong> — Event list, filters, details, join/leave, waiting count &amp; status.<br>
<strong>E3. Entrant — Profile &amp; History</strong> — Create/update profile, contact info, delete profile, history of outcomes.<br>
<strong>E4. Entrant — Invitations &amp; Notifications</strong> — Chosen/not‑chosen notifications, opt‑out, accept/decline.<br>
<strong>E5. QR &amp; Deep Links</strong> — Scan QR to open event details; cold‑start deep links; poster display.<br>
<strong>E6. Organizer — Event Management &amp; Posters</strong> — Create/update, publish/unpublish, registration window, poster upload/update, QR generation.<br>
<strong>E7. Organizer — Lottery &amp; Attendee Lists</strong> — Configure sample size, draw winners, replacements, chosen/cancelled/final lists.<br>
<strong>E8. Organizer — Communication &amp; Export</strong> — Segment notifications (waiting/selected/cancelled) and CSV export.<br>
<strong>E9. Admin — Moderation &amp; Audit</strong> — Browse/remove events/profiles/images, review notification logs, remove violating organizers.<br>
<strong>E10. Geolocation (Optional)</strong> — Capture join location (with consent), map view, toggle geo requirement.<br>
<strong>E11. Accessibility &amp; UX</strong> — TalkBack labels, touch targets, empty/loading/error states.<br>
<strong>E12. Quality Engineering</strong> — Unit/UI tests, CI, analytics/crash handling.</p>
<p><em>Epic "Done" means: feature observable on device, persisted in Firebase with rules, tests included for core flows, and basic error/empty/loading states implemented.</em></p>
<hr>
<h2>Backlog (Now → Next → Later)</h2>
<p><strong>Columns:</strong> ID • Title • Story • Epic • Priority (MUST/SHOULD/COULD) • Points • Acceptance (condensed) • Dependencies</p>
<h3>NOW (Release 1 — MVP)</h3>

ID | Title | Story | Epic | Priority | Pts | Acceptance (condensed) | Deps
-- | -- | -- | -- | -- | -- | -- | --
US 01.07.01 | Device identification | As an entrant, I want to be identified by my device so I don’t need a username/password. | E1 | MUST | 3 | On first open, store stable device token; use for profile lookup. | E1
E1‑Data | Firebase baseline | As a dev, I need Firebase project, collections, rules. | E1 | MUST | 5 | Firestore/Storage configured; security rules draft; seed script. | —
E1‑Notif | Notifications plumbing | As a dev, I need FCM + in‑app channels. | E1 | MUST | 5 | Foreground/background notifications reliable; local fallback. | E1‑Data
US 02.01.01 | Create event & QR | As an organizer I want to create an event and generate a QR that links to it. | E6 | MUST | 5 | Create form saves event; QR image generated & shareable; scanning opens event. | E1‑Data, E5
US 02.01.04 | Registration window | As an organizer, I want to set a registration period. | E6 | MUST | 3 | List/details show Open/Closed with countdown; draw blocked until closed. | US 02.01.01
US 01.01.03 | Browse events | As an entrant, I want to see events I can join. | E2 | MUST | 3 | Visible list of open/published events; shows place/date/status. | E1‑Data
US 01.06.01 | Scan QR → Details | As an entrant, I want to view event details by scanning a QR. | E5 | MUST | 3 | QR scan opens correct event from cold start. | E1‑Data
US 01.06.02 | Join from details | As an entrant, I want to sign up from event details. | E2/E5 | MUST | 3 | Join adds profile to waiting list; button toggles to “Leave”. | US 01.06.01
US 01.01.01 | Join waiting list | As an entrant, I want to join a waiting list. | E2 | MUST | 2 | Join succeeds once; dup joins prevented; success toast. | E1‑Data
US 01.01.02 | Leave waiting list | As an entrant, I want to leave a waiting list. | E2 | MUST | 2 | Leave removes entrant; immediate state update offline/online. | US 01.01.01
US 02.05.02 | Configure sample size | As an organizer I want to set how many attendees to register. | E7 | MUST | 3 | Capacity/sample size validated; stored on event. | US 02.01.01
US 02.05.01 | Send invites to chosen | As an organizer I want to notify chosen entrants. | E7/E8 | MUST | 5 | Random draw marks Invited; invites sent; audit log saved. | E1‑Notif, US 02.05.02
US 01.05.02 | Accept invitation | As an entrant I want to accept when chosen. | E4 | MUST | 3 | Accept → Enrolled; capacity decrements; prevents over‑enroll. | US 02.05.01
US 01.05.03 | Decline invitation | As an entrant I want to decline when chosen. | E4 | MUST | 2 | Decline frees slot; entrant excluded from same draw. | US 02.05.01
US 01.04.01 | Notified when chosen | As an entrant I want a chosen notification. | E4 | MUST | 2 | Push/in‑app notice; badge on Event card. | E1‑Notif
US 02.06.03 | Final enrolled list | As an organizer I want to see final enrolled entrants. | E7 | MUST | 3 | "Final list" shows enrolled up to capacity. | US 01.05.02


<hr>
<h2>Acceptance Criteria Samples</h2>
<p><strong>US 02.05.01 – Send invites to chosen</strong></p>
<ul>
<li>
<p><em>Given</em> registration closed and sample size set, <em>when</em> the organizer taps <strong>Draw winners</strong>, <em>then</em> the system randomly selects unique entrants up to the sample size and marks them <strong>Invited</strong>.</p>
</li>
<li>
<p><em>Given</em> invites are sent, <em>when</em> delivery succeeds/fails, <em>then</em> a log entry is stored with timestamp and status.</p>
</li>
<li>
<p><em>Then</em> not‑chosen entrants remain on the waiting list and may be considered for replacements.</p>
</li>
</ul>
<p><strong>US 01.05.02 – Accept invitation</strong></p>
<ul>
<li>
<p><em>Given</em> the entrant is <strong>Invited</strong>, <em>when</em> they tap <strong>Accept</strong> before expiry, <em>then</em> their status becomes <strong>Enrolled</strong> and available capacity decrements atomically.</p>
</li>
<li>
<p><em>Then</em> further accepts beyond capacity are blocked with a friendly message.</p>
</li>
</ul>
<p><strong>US 02.06.04 – Cancel non‑responders</strong></p>
<ul>
<li>
<p><em>Given</em> an invite expires or the organizer cancels, <em>then</em> the entrant moves to <strong>Cancelled</strong> with reason and timestamp.</p>
</li>
<li>
<p><em>When</em> replacements are drawn, <em>then</em> cancelled entrants are excluded from selection.</p>
</li>
</ul>
<p><em>(All remaining stories follow similar Given/When/Then patterns.)</em></p>
<hr>
<h2>Initial Data Model</h2>
<ul>
<li>
<p><strong>events</strong>: { id, title, description, location, dateTime(s), registrationStart, registrationEnd, capacity, sampleSize, price, organizerId, status, posterUrl, requiresGeo }</p>
</li>
<li>
<p><strong>waitingLists</strong>: { eventId, entrantId, joinedAt, joinGeo? }</p>
</li>
<li>
<p><strong>invites</strong>: { eventId, entrantId, state: Invited|Accepted|Declined|Expired|Cancelled, sentAt, respondedAt, expiresAt }</p>
</li>
<li>
<p><strong>profiles</strong>: { id (deviceId), name, email, phone?, createdAt, active }</p>
</li>
<li>
<p><strong>notifications</strong>: { id, toUserId|toSegment, eventId?, type, payload, status, createdAt, sentAt }</p>
</li>
<li>
<p><strong>auditLogs</strong>: { id, actorId, action, entityType, entityId, ts }</p>
</li>
</ul>
<hr>
<h2>Non‑Functional Requirements</h2>
<ul>
<li>
<p><strong>Platforms:</strong> Android per course guidelines; graceful offline (optimistic join/leave).</p>
</li>
<li>
<p><strong>Accessibility:</strong> TalkBack labels, 48dp touch targets, color contrast.</p>
</li>
<li>
<p><strong>Privacy:</strong> Minimal PII; opt‑in for geo; profile deletion supported.</p>
</li>
<li>
<p><strong>Security:</strong> Firestore rules per role (entrant/organizer/admin).</p>
</li>
<li>
<p><strong>Quality:</strong> Unit tests for repositories; Espresso for key flows; CI builds; crash &amp; analytics.</p>
</li>
</ul>
<hr>
<h2>Sprint Plan (Example)</h2>
<ul>
<li>
<p><strong>Sprint 1 (Foundations &amp; Entrant MVP):</strong> E1‑Data, Device ID, Event list &amp; details, Join/Leave, QR → Details, basic notifications.</p>
</li>
<li>
<p><strong>Sprint 2 (Lottery &amp; Organizer):</strong> Create/publish, registration window, sample size, draw winners, invites, accept/decline, final list, chosen/not‑chosen notifications.</p>
</li>
<li>
<p><strong>Sprint 3 (Dashboards &amp; Admin):</strong> Organizer lists (chosen/cancelled/final), CSV export, mass notifications (selected), posters, profile &amp; history, admin browse/remove, notification logs.</p>
</li>
<li>
<p><strong>Sprint 4 (Optional &amp; Polish):</strong> Geo features, event series, filters, accessibility sweeps, hardening &amp; test coverage.</p>
</li>
</ul>
<hr>
<h2>Definitions (DoR/DoD)</h2>
<ul>
<li>
<p><strong>Definition of Ready (DoR):</strong> Story includes goal, acceptance criteria, UI sketch/reference, data fields, estimate, and no external blocker.</p>
</li>
<li>
<p><strong>Definition of Done (DoD):</strong> Code merged with tests, UI reviewed, analytics/alerts wired, release notes updated, demoable on device.</p>
</li>
</ul>
<hr>
<h2>Risks &amp; Assumptions</h2>
<ul>
<li>
<p><strong>Messaging delivery:</strong> FCM quota or delivery variability → Provide in‑app inbox fallback.</p>
</li>
<li>
<p><strong>Device ID persistence:</strong> Device resets/reinstalls may change ID → (Stretch) re‑link via email code.</p>
</li>
<li>
<p><strong>Fairness &amp; reproducibility:</strong> Use platform RNG; (Optional) log draw seed for audit.</p>
</li>
</ul>
<blockquote>
<p>Mapping note: All provided course user stories (US xx.xx.xx) are included and traced to epics with MoSCoW priorities and initial point estimates for planning.</p>
</blockquote></body></html># Event Lottery System App — Product Backlog (Wiki)

**Course:** CMPUT 301 — Software Engineering
**Project:** Event Lottery System Application
**Last Updated:** 2025‑10‑20
**Owners:** Product Owner (PO): TBD • Tech Lead: TBD • QA Lead: TBD

---

## Page Index

* [[Product Vision](https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#product-vision)](#product-vision)
* [[Release Plan](https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#release-plan)](#release-plan)
* [[Epics](https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#epics)](#epics)
* [[Backlog (Now → Next → Later)](https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#backlog-now--next--later)](#backlog-now--next--later)
* [[Acceptance Criteria Samples](https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#acceptance-criteria-samples)](#acceptance-criteria-samples)
* [[Initial Data Model](https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#initial-data-model)](#initial-data-model)
* [[Non‑Functional Requirements](https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#non-functional-requirements)](#non-functional-requirements)
* [[Sprint Plan (Example)](https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#sprint-plan-example)](#sprint-plan-example)
* [[Definitions (DoR/DoD)](https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#definitions-dordod)](#definitions-dordod)
* [[Risks & Assumptions](https://chatgpt.com/c/68f6cec1-22b8-8333-8d89-5a6a6e1e3662#risks--assumptions)](#risks--assumptions)

---

## Product Vision

Build a simple, fair, and accessible Android app for high‑demand community events. Instead of first‑come‑first‑serve, entrants join a **waiting list** during a **registration window**; organizers run a **lottery** to invite a **sample** to sign up; admins keep the platform clean and safe.

---

## Release Plan

* **Release 1 (MVP):** Entrant discovery, QR → Event Details, join/leave waiting list, organizer create/publish with registration period, simple lottery & invitations, accept/decline, device‑ID loginless identification, Firebase persistence, basic notifications.
* **Release 2:** Organizer dashboards (chosen/cancelled/final), CSV export, mass notifications, posters, entrant profile & history, admin browse/remove content and review notification logs.
* **Release 3 (Optional):** Geo features (join location, geo requirement), event series/recurrence, richer filtering, accessibility polish.

---

## Epics

**E1. Core Platform & Data** — Firebase setup, repositories, security rules, device‑ID identity, notifications plumbing, audit logging.
**E2. Entrant — Discover & Waiting List** — Event list, filters, details, join/leave, waiting count & status.
**E3. Entrant — Profile & History** — Create/update profile, contact info, delete profile, history of outcomes.
**E4. Entrant — Invitations & Notifications** — Chosen/not‑chosen notifications, opt‑out, accept/decline.
**E5. QR & Deep Links** — Scan QR to open event details; cold‑start deep links; poster display.
**E6. Organizer — Event Management & Posters** — Create/update, publish/unpublish, registration window, poster upload/update, QR generation.
**E7. Organizer — Lottery & Attendee Lists** — Configure sample size, draw winners, replacements, chosen/cancelled/final lists.
**E8. Organizer — Communication & Export** — Segment notifications (waiting/selected/cancelled) and CSV export.
**E9. Admin — Moderation & Audit** — Browse/remove events/profiles/images, review notification logs, remove violating organizers.
**E10. Geolocation (Optional)** — Capture join location (with consent), map view, toggle geo requirement.
**E11. Accessibility & UX** — TalkBack labels, touch targets, empty/loading/error states.
**E12. Quality Engineering** — Unit/UI tests, CI, analytics/crash handling.

*Epic "Done" means: feature observable on device, persisted in Firebase with rules, tests included for core flows, and basic error/empty/loading states implemented.*

---

## Backlog (Now → Next → Later)

**Columns:** ID • Title • Story • Epic • Priority (MUST/SHOULD/COULD) • Points • Acceptance (condensed) • Dependencies

### NOW (Release 1 — MVP)

| ID          | Title                  | Story                                                                                    | Epic  | Priority | Pts | Acceptance (condensed)                                                         | Deps                  |
| ----------- | ---------------------- | ---------------------------------------------------------------------------------------- | ----- | -------- | --: | ------------------------------------------------------------------------------ | --------------------- |
| US 01.07.01 | Device identification  | As an entrant, I want to be identified by my device so I don’t need a username/password. | E1    | MUST     |   3 | On first open, store stable device token; use for profile lookup.              | E1                    |
| E1‑Data     | Firebase baseline      | As a dev, I need Firebase project, collections, rules.                                   | E1    | MUST     |   5 | Firestore/Storage configured; security rules draft; seed script.               | —                     |
| E1‑Notif    | Notifications plumbing | As a dev, I need FCM + in‑app channels.                                                  | E1    | MUST     |   5 | Foreground/background notifications reliable; local fallback.                  | E1‑Data               |
| US 02.01.01 | Create event & QR      | As an organizer I want to create an event and generate a QR that links to it.            | E6    | MUST     |   5 | Create form saves event; QR image generated & shareable; scanning opens event. | E1‑Data, E5           |
| US 02.01.04 | Registration window    | As an organizer, I want to set a registration period.                                    | E6    | MUST     |   3 | List/details show Open/Closed with countdown; draw blocked until closed.       | US 02.01.01           |
| US 01.01.03 | Browse events          | As an entrant, I want to see events I can join.                                          | E2    | MUST     |   3 | Visible list of open/published events; shows place/date/status.                | E1‑Data               |
| US 01.06.01 | Scan QR → Details      | As an entrant, I want to view event details by scanning a QR.                            | E5    | MUST     |   3 | QR scan opens correct event from cold start.                                   | E1‑Data               |
| US 01.06.02 | Join from details      | As an entrant, I want to sign up from event details.                                     | E2/E5 | MUST     |   3 | Join adds profile to waiting list; button toggles to “Leave”.                  | US 01.06.01           |
| US 01.01.01 | Join waiting list      | As an entrant, I want to join a waiting list.                                            | E2    | MUST     |   2 | Join succeeds once; dup joins prevented; success toast.                        | E1‑Data               |
| US 01.01.02 | Leave waiting list     | As an entrant, I want to leave a waiting list.                                           | E2    | MUST     |   2 | Leave removes entrant; immediate state update offline/online.                  | US 01.01.01           |
| US 02.05.02 | Configure sample size  | As an organizer I want to set how many attendees to register.                            | E7    | MUST     |   3 | Capacity/sample size validated; stored on event.                               | US 02.01.01           |
| US 02.05.01 | Send invites to chosen | As an organizer I want to notify chosen entrants.                                        | E7/E8 | MUST     |   5 | Random draw marks **Invited**; invites sent; audit log saved.                  | E1‑Notif, US 02.05.02 |
| US 01.05.02 | Accept invitation      | As an entrant I want to accept when chosen.                                              | E4    | MUST     |   3 | Accept → **Enrolled**; capacity decrements; prevents over‑enroll.              | US 02.05.01           |
| US 01.05.03 | Decline invitation     | As an entrant I want to decline when chosen.                                             | E4    | MUST     |   2 | Decline frees slot; entrant excluded from same draw.                           | US 02.05.01           |
| US 01.04.01 | Notified when chosen   | As an entrant I want a chosen notification.                                              | E4    | MUST     |   2 | Push/in‑app notice; badge on Event card.                                       | E1‑Notif              |
| US 02.06.03 | Final enrolled list    | As an organizer I want to see final enrolled entrants.                                   | E7    | MUST     |   3 | "Final list" shows enrolled up to capacity.                                    | US 01.05.02           |

### NEXT (Release 2)

| ID          | Title                    | Story                                                          | Epic  | Priority | Pts | Acceptance (condensed)                                 | Deps        |
| ----------- | ------------------------ | -------------------------------------------------------------- | ----- | -------- | --: | ------------------------------------------------------ | ----------- |
| US 01.02.01 | Create profile           | As an entrant, I want to provide name, email, optional phone.  | E3    | SHOULD   |   3 | Persist profile; validated; linked to device ID.       | E1‑Data     |
| US 01.02.02 | Update profile           | As an entrant, I want to update contact info.                  | E3    | SHOULD   |   2 | Changes reflected across invites/history.              | US 01.02.01 |
| US 01.02.03 | View history             | As an entrant, I want to see event history and outcomes.       | E3    | SHOULD   |   3 | Past events labeled Selected/Not Selected/Declined.    | E1‑Data     |
| US 01.02.04 | Delete profile           | As an entrant, I want to delete my profile.                    | E3    | SHOULD   |   5 | Delete or soft‑delete PII; warnings and confirmation.  | US 01.02.01 |
| US 01.04.02 | Notified when not chosen | As an entrant I want a not‑chosen notification.                | E4    | SHOULD   |   2 | Message sent after draw completes; app inbox visible.  | E1‑Notif    |
| US 01.04.03 | Opt out of notifications | As an entrant I want to opt out of organizer/admin messages.   | E4    | SHOULD   |   3 | Consent stored; non‑critical messages suppressed.      | E1‑Notif    |
| US 01.01.04 | Filter events            | As an entrant, I want to filter events.                        | E2    | SHOULD   |   3 | Filter by category/date/location; empty state.         | US 01.01.03 |
| US 01.05.04 | Waiting list size        | As an entrant, I want to know total entrants.                  | E2    | SHOULD   |   1 | Count displayed; updates near‑real‑time.               | E1‑Data     |
| US 01.05.05 | Lottery criteria info    | As an entrant, I want to know the selection criteria.          | E2/E7 | SHOULD   |   1 | “How selection works” section on details/draw.         | —           |
| US 02.03.01 | Limit waiting list       | As an organizer I want to cap entrants.                        | E6    | SHOULD   |   3 | Cap enforced with friendly full state.                 | US 02.01.01 |
| US 02.02.01 | View entrants            | As an organizer I want to see entrants on my waiting list.     | E6    | SHOULD   |   3 | List with contact & join time.                         | US 02.01.01 |
| US 02.06.01 | View chosen list         | As an organizer I want to view chosen entrants.                | E7    | SHOULD   |   2 | Per‑entrant state (Invited/Accepted/Declined/Expired). | US 02.05.01 |
| US 02.06.02 | View cancelled list      | As an organizer I want to see cancelled entrants.              | E7    | SHOULD   |   2 | Cancelled tab with reason.                             | US 02.06.04 |
| US 02.06.04 | Cancel non‑responders    | As an organizer I want to cancel entrants that didn’t sign up. | E7    | SHOULD   |   3 | Manual cancel + optional auto‑expiry window.           | US 02.05.01 |
| US 02.05.03 | Replacement draw         | As an organizer I want to draw replacements.                   | E7    | SHOULD   |   3 | Excludes declined/cancelled; fills capacity.           | US 02.06.04 |
| US 02.07.02 | Notify selected entrants | As an organizer I want to message selected entrants.           | E8    | SHOULD   |   2 | Bulk send; respects opt‑outs; logged.                  | E1‑Notif    |
| US 02.06.05 | Export CSV               | As an organizer I want to export the final list.               | E8    | SHOULD   |   2 | CSV: name, email, phone, status, timestamp.            | US 02.06.03 |
| US 02.04.01 | Upload poster            | As an organizer I want to upload a poster.                     | E6    | SHOULD   |   3 | Stored in Firebase Storage; visible on details.        | E1‑Data     |
| US 02.04.02 | Update poster            | As an organizer I want to update a poster.                     | E6    | SHOULD   |   2 | Versioned or overwrite; cache busting handled.         | US 02.04.01 |
| US 03.04.01 | Admin browse events      | As an admin, I want to browse events.                          | E9    | SHOULD   |   2 | List with status & owner; filter/search.               | E1‑Data     |
| US 03.05.01 | Admin browse profiles    | As an admin, I want to browse profiles.                        | E9    | SHOULD   |   2 | Basic PII columns; search and pagination.              | E1‑Data     |
| US 03.08.01 | Review notification logs | As an admin, I want to review logs.                            | E9    | SHOULD   |   3 | Filter by organizer/event/time; delivery results.      | E1‑Notif    |
| US 03.01.01 | Remove events            | As an admin, I want to remove events.                          | E9    | SHOULD   |   3 | Soft‑delete with reason; organizer notified.           | US 03.04.01 |
| US 03.02.01 | Remove profiles          | As an admin, I want to remove profiles.                        | E9    | SHOULD   |   3 | Soft‑delete with reason; retention policy applied.     | US 03.05.01 |
| US 03.03.01 | Remove images            | As an admin, I want to remove images.                          | E9    | SHOULD   |   2 | Poster removal shows placeholder.                      | US 03.04.01 |

### LATER (Release 3 — Optional)

| ID          | Title                     | Story                                                     | Epic | Priority | Pts | Acceptance (condensed)                               | Deps        |
| ----------- | ------------------------- | --------------------------------------------------------- | ---- | -------- | --: | ---------------------------------------------------- | ----------- |
| US 02.02.02 | Map of join locations     | As an organizer I want to see where entrants joined.      | E10  | COULD    |   5 | Clustered map; consent surfaced to entrants.         | E10‑Base    |
| US 02.02.03 | Toggle geo requirement    | As an organizer I want to enable/disable geo requirement. | E10  | COULD    |   3 | Join blocked if outside radius when enabled.         | US 02.02.02 |
| E10‑Base    | Geo capture & storage     | As a dev, capture device location at join time (consent). | E10  | COULD    |   5 | Runtime permission; store coarse lat/lng & accuracy. | E1‑Data     |
| US 02.07.01 | Notify waiting list       | As an organizer I want to notify all on waiting list.     | E8   | COULD    |   2 | Bulk send; throttled; respects opt‑outs.             | E1‑Notif    |
| US 02.07.03 | Notify cancelled entrants | As an organizer I want to notify all cancelled entrants.  | E8   | COULD    |   2 | Bulk template send.                                  | E1‑Notif    |
| E6‑Series   | Event series/recurrence   | As an organizer I want to create a series across dates.   | E6   | COULD    |   8 | Recurring set; per‑date capacity; shared poster.     | US 02.01.01 |
| E2‑Status   | Registration status UX    | As an entrant I want clear time remaining.                | E2   | COULD    |   1 | Badges: "Opens in…/Closes in…/Closed".               | US 02.01.04 |
| US 03.06.01 | Admin browse images       | As an admin, I want to browse uploaded images.            | E9   | COULD    |   2 | Paginated gallery; filters.                          | E1‑Data     |
| US 03.07.01 | Remove organizers         | As an admin I want to remove violating organizers.        | E9   | COULD    |   3 | Role revoke; transfer/disable events.                | US 03.04.01 |

---

## Acceptance Criteria Samples

**US 02.05.01 – Send invites to chosen**

* *Given* registration closed and sample size set, *when* the organizer taps **Draw winners**, *then* the system randomly selects unique entrants up to the sample size and marks them **Invited**.
* *Given* invites are sent, *when* delivery succeeds/fails, *then* a log entry is stored with timestamp and status.
* *Then* not‑chosen entrants remain on the waiting list and may be considered for replacements.

**US 01.05.02 – Accept invitation**

* *Given* the entrant is **Invited**, *when* they tap **Accept** before expiry, *then* their status becomes **Enrolled** and available capacity decrements atomically.
* *Then* further accepts beyond capacity are blocked with a friendly message.

**US 02.06.04 – Cancel non‑responders**

* *Given* an invite expires or the organizer cancels, *then* the entrant moves to **Cancelled** with reason and timestamp.
* *When* replacements are drawn, *then* cancelled entrants are excluded from selection.

*(All remaining stories follow similar Given/When/Then patterns.)*

---

## Initial Data Model

* **events**: { id, title, description, location, dateTime(s), registrationStart, registrationEnd, capacity, sampleSize, price, organizerId, status, posterUrl, requiresGeo }
* **waitingLists**: { eventId, entrantId, joinedAt, joinGeo? }
* **invites**: { eventId, entrantId, state: Invited|Accepted|Declined|Expired|Cancelled, sentAt, respondedAt, expiresAt }
* **profiles**: { id (deviceId), name, email, phone?, createdAt, active }
* **notifications**: { id, toUserId|toSegment, eventId?, type, payload, status, createdAt, sentAt }
* **auditLogs**: { id, actorId, action, entityType, entityId, ts }

---

## Non‑Functional Requirements

* **Platforms:** Android per course guidelines; graceful offline (optimistic join/leave).
* **Accessibility:** TalkBack labels, 48dp touch targets, color contrast.
* **Privacy:** Minimal PII; opt‑in for geo; profile deletion supported.
* **Security:** Firestore rules per role (entrant/organizer/admin).
* **Quality:** Unit tests for repositories; Espresso for key flows; CI builds; crash & analytics.

---

## Sprint Plan (Example)

* **Sprint 1 (Foundations & Entrant MVP):** E1‑Data, Device ID, Event list & details, Join/Leave, QR → Details, basic notifications.
* **Sprint 2 (Lottery & Organizer):** Create/publish, registration window, sample size, draw winners, invites, accept/decline, final list, chosen/not‑chosen notifications.
* **Sprint 3 (Dashboards & Admin):** Organizer lists (chosen/cancelled/final), CSV export, mass notifications (selected), posters, profile & history, admin browse/remove, notification logs.
* **Sprint 4 (Optional & Polish):** Geo features, event series, filters, accessibility sweeps, hardening & test coverage.

---

## Definitions (DoR/DoD)

* **Definition of Ready (DoR):** Story includes goal, acceptance criteria, UI sketch/reference, data fields, estimate, and no external blocker.
* **Definition of Done (DoD):** Code merged with tests, UI reviewed, analytics/alerts wired, release notes updated, demoable on device.

---

## Risks & Assumptions

* **Messaging delivery:** FCM quota or delivery variability → Provide in‑app inbox fallback.
* **Device ID persistence:** Device resets/reinstalls may change ID → (Stretch) re‑link via email code.
* **Fairness & reproducibility:** Use platform RNG; (Optional) log draw seed for audit.

> Mapping note: All provided course user stories (US xx.xx.xx) are included and traced to epics with MoSCoW priorities and initial point estimates for planning.