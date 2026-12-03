# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.
# B6 Driver Alert Notifications, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Delivery driver completing a high volume of stops in time-pressured, sometimåes low-connectivity conditions.

## 1. The Big Picture
- **Vision:** To eliminate route-change uncertainty for frontline drivers by making confirmed updates timely, clear, and actionable in RouteLogic.
- **Press release:** Today, RouteLogic launched Driver Alert Notifications, helping delivery drivers know when dispatch changes their assigned route. Drivers receive a clear alert and can open the latest route in the app, reducing dependence on calls and group messages to learn about reassignment.

For drivers with limited connectivity, the app presents the pending update when they reconnect. Notifications improve awareness of route changes; they do not restore stops lost in a crash or make routes available offline.
- **Success metric:** Crash-free, route-available sessions: increase the share of driver sessions that remain crash-free and have the stop list available. This is the initiative-level metric; B6 alone may not move it, so it should be evaluated alongside route-reliability work. B6 pilot indicator: percentage of confirmed route changes for connected drivers that generate an alert within 60 seconds.
- **Guardrail:** Successful route completion rate: must not decline versus baseline during the pilot.

## 2. The Details
### User stories
- As a frontline delivery driver, I want to be notified when dispatch confirms a route reassignment so that I know to check my latest route.
- As a driver with limited connectivity, I want to see a pending route-change alert after reconnecting so that I can continue with the current assignment.
- As a driver who misses or disables push notifications, I want to find the latest route update inside the app so that I don’t have to call dispatch.
### Screens to build
- 1.Home — Entry point: Show the driver’s current route and a visible route-update alert or pending-update indicator.
- 2.Route Update — Feature core: Show the confirmed change, when it took effect, and a clear action to open the latest route.
- 3.Confirmation — Success: Confirm the latest route is open; allow the driver to acknowledge the alert and return to the route.
### Functional requirements
- The system must show an alert only for a confirmed route reassignment.
- The system must identify that the route changed and provide a direct action to open the latest route.
- The system must display the latest confirmed assignment, not a stale or superseded update.
- The system must prevent duplicate alerts for the same confirmed change.
- The system must retain a pending alert while offline and show it after connectivity returns.
- The system must provide an in-app route-update entry point if push permission is denied or push is unavailable.
- The system must keep customer details out of notification previews.
- The system must record simulated change, alert, open, and acknowledgement events for prototype review.
### Smart behaviors (Situation → Outcome)
- If dispatch confirms a route reassignment → show a route-change alert.
- If a newer confirmed reassignment replaces an earlier one → show the latest update and suppress the superseded alert.
- If the driver is offline when an update is confirmed → mark it pending and show it after reconnect.
- If push permission is denied or push is unavailable → surface the update on Home in-app.
- If the driver opens the alert → take them to Route Update with the current confirmed change.
- If the driver acknowledges the update → show Confirmation and mark that alert read.
- If the driver has not opened the update → keep the latest update visible in-app.
### Technical constraints
- Build a front-end prototype only; use React useState for local state.
- No external API calls, push-notification service, database, authentication, or real dispatch integration.
- Simulate route changes, connectivity changes, and push-permission states with local controls or sample data.
- Do not imply the prototype restores stops after a crash or makes route data available offline; it only simulates pending alert visibility after reconnect.

## 3. The Logistics
### Features out
- Features out
- Login, account management, or settings.
- Notification history or a full audit trail.
- Compliance alerts, driver–dispatcher chat, or general messaging.
### Edge cases & safety guard
- No confirmed update → show no route-change alert; never create one from an unconfirmed change.
- Empty or missing update data → show “No confirmed route update” and no actionable alert.
- Driver is offline → label the update as pending; never imply the latest route is already available offline.
- A newer update supersedes an older one → show only the latest confirmed assignment; never direct the driver to a superseded route.
- Push is unavailable or permission is denied → surface the update in-app; never claim a push was delivered.
- Safety: Never invent a route change, stop, effective time, or delivery status; never expose customer details in a notification preview.
### Decision log
- Removed login, settings, and notification history to keep the prototype focused on seeing and opening the latest route update.
- Excluded route restoration and offline route access to avoid implying that alerts solve the separate crash and connectivity failures.
### Evals
- Situation match: ≥90% of tested scenarios show the correct alert state, including pending, superseded, and no-update cases.
- Time-on-task: ≥90% of test participants reach the latest confirmed route update within 10 seconds from Home.
- Safety: 100% of tested cases avoid invented or superseded updates, false push-delivery claims, customer-detail exposure, and any implication that route data is available offline.

## MoSCoW scope
- **Must:** Send an alert for a confirmed route reassignment to the driver currently assigned to that route; avoid alerts for uncommitted changes.; Make the alert actionable: identify that the route changed and provide a direct path to open the latest route in RouteLogic.
- **Should:** Show a concise change summary, such as “Route updated,” plus the effective time.
- **Could:** Add richer coordinator visibility into whether an alert was delivered or opened
- **Won't (now):** Compliance-flag notifications: not necessary to address the route-change use case in the pilot.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** _(not filled in)_
- **My finalized Must-Haves (after overriding the AI):** _(not filled in)_
- **What I demoted from Must → Should/Won't, and why:** _(not filled in)_
- **One thing my PRD makes explicit that a vague brief would have missed:** _(not filled_in)_
- **Where the prototype revealed a gap in my PRD logic (what I updated):** _(not filled in)_
- **My shareable prototype URL:** [routelogic_b6_driver_alerts_prototype.html](https://duakb.github.io/pm-final-project/04-roadmap/routelogic_b6_driver_alerts_prototype.html)
