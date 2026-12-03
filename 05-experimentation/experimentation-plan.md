# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.
> # A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | RouteLogic launched Driver Alert Notifications, helping delivery drivers know when dispatch changes their assigned route. Drivers receive a clear alert and can open the latest route in the app, reducing dependence on calls and group messages to learn about reassignment. |
| Persona | Delivery driver completing a high volume of stops in time-pressured, sometimes low-connectivity conditions. |
| Expected outcome | RouteLogic will make essential, time-sensitive coordination easier to complete in one place, without users leaving the app for a manual communication. while keeping advanced enterprise capabilities available without burdening everyday workflows. |
| Primary success metric | Crash-free, route-available sessions |
| Baseline rate | the app can crash when a route exceeds approximately 40 stops, losing the remaining route from the active session |
| Guardrail metric | Successful route completion rate:  routes completed successfully ÷ routes started, compared between treatment and control. |
| Guardrail boundary | Proposed: treatment must not be more than  2 percentage points below control . Confirm this tolerance with stakeholders before launch; it is not established by the supplied research. |
| Second guardrail | · |
| Minimum Detectable Effect | 10 |
| Sample size per arm | 3,841 |
| Traffic split | 50/50 |
| Test duration | 4 weeks |
| Significance threshold | 0.05 |

## Control vs. Variant
- **Control (A):** Drivers receive the current RouteLogic experience without B6 Driver Alert Notifications for confirmed route reassignments. Bug report BUG-2044 says reassignments take 8–15 minutes to propagate and there is no push notification on route change; the dispatcher interview reports drivers may act on stale routes and the team uses WhatsApp as “the real system.”

The reported moment of misery—an app crash losing remaining stops and a 20-minute call to the office (UXR-03)—is not addressed by B6. The supplied material contains no M3 funnel data or measured baseline for route-update opens; capture those before interpreting experiment results.
- **Variant (B):** Enable the B6 confirmed route-reassignment alert flow. No other product or workflow change is included.

M4 PRD screen descriptions — copied verbatim:

Home — Entry point: Show the driver’s current route and a visible route-update alert or pending-update indicator.

Route Update — Feature core: Show the confirmed change, when it took effect, and a clear action to open the latest route.

Confirmation — Success: Confirm the latest route is open; allow the driver to acknowledge the alert and return to the route.

Relevant M4 functional requirements — copied verbatim:

The system must show an alert only for a confirmed route reassignment.

The system must identify that the route changed and provide a direct action to open the latest route.

The system must display the latest confirmed assignment, not a stale or superseded update.

The system must prevent duplicate alerts for the same confirmed change.

The system must retain a pending alert while offline and show it after connectivity returns.

The system must provide an in-app route-update entry point if push permission is denied or push is unavailable.
- **Held constant (isolation check):** App version and all UI outside the B6 route-change alert flow.

Route assignment, confirmation, and propagation logic; the existing 8–15-minute propagation behavior must not be changed as part of this test.

Route data, route optimization, stop lists, and crash/offline behavior.

Existing notification types, notification permissions, and onboarding, except for the B6 alert itself.

Dispatcher processes, training, and access to WhatsApp, calls, or other coordination channels.

Eligibility rules, measurement definitions, and instrumentation in both arms.

Experiment caveat: B6 alerts can only surface a confirmed change once it is available to the driver. They do not fix assignment propagation delays, recover stops after a crash, or make route details available offline. Keep those behaviors unchanged and analyze connected versus offline/reconnect cases separately.

## Hypothesis
> I believe that RouteLogic launched Driver Alert Notifications, helping delivery drivers know when dispatch changes their assigned route. Drivers receive a clear alert and can open the latest route in the app, reducing dependence on calls and group messages to learn about reassignment. for Delivery driver completing a high volume of stops in time-pressured, sometimes low-connectivity conditions. will result in RouteLogic will make essential, time-sensitive coordination easier to complete in one place, without users leaving the app for a manual communication. while keeping advanced enterprise capabilities available without burdening everyday workflows., as measured by a 10 change in Crash-free, route-available sessions within 4 weeks. We will protect Successful route completion rate:  routes completed successfully ÷ routes started, compared between treatment and control. throughout the test.

## Shipping criteria
> We will **ship** if Crash-free, route-available sessions improves by ≥ 10 at 0.05 and Successful route completion rate:  routes completed successfully ÷ routes started, compared between treatment and control. does not reach Proposed: treatment must not be more than  2 percentage points below control . Confirm this tolerance with stakeholders before launch; it is not established by the supplied research. after 4 weeks.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 4 weeks, no results reviewed before this date.


## Overview

_A high-level validation strategy to test your hypothesis before full-scale development._

_____

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | _____ |
| Experiment design (A/B, etc.) | _____ |
| Primary metric | _____ |
| Guardrail metric | _____ |
| Decision rule (ship / kill / pivot) | _____ |

## Findings & decision _(after running it)_

_____
