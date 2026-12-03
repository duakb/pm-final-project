# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.
# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Delivery driver completing a high volume of stops in time-pressured, sometimes low-connectivity conditions.
- **Goal , what this user is ultimately trying to achieve:** Complete stops quickly and reliably without contacting dispatch or maintaining a backup process.
- **Friction / moment of misery , the specific pain blocking their goal:** Route access can fail during crashes or loss of signal and driver doesn't have access to the remaining stops
- **Current workaround , the external tool or manual process they rely on (M2):** drivers report texting dispatch and keeping paper manifests or screenshots as workarounds.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** We must protect user satisfaction and enterprise retention by removing the coordination friction that forces frontline teams to leave RouteLogic for spreadsheets and group texts.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For dispatchers and drivers, RouteLogic will make essential, time-sensitive coordination easier to complete in one place, while keeping advanced enterprise capabilities available without burdening everyday workflows.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** I would say this is true for coordinators, but not necessarily for drivers. The low scheduling adoption (42%) among coordinators and AI predictive ETAs(%23) could indicate that the current tools or processes are not fully aligned with their needs, However, I wouldn't directly link this to the M2 moment of misery. The main contributor to the M2 pain point is more related to system stability issues rather than feature adoption.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** There are more steps in this workflow compared to manual processes. It means that Load fleet and assign routes and log compliance checks works without manual workarounds but still takes a lot of time. Drivers might be spending more time to complete the shift handoff via app because of the signal issues or app crashes.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** reporting and scheduling

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** The app crashed mid-route and lost my remaining stops. I had to call the office to read them to me off a screen. Twenty minutes gone
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** On Android 12/13, the app can crash when a route exceeds approximately 40 stops, losing the remaining route from the active session
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** delivery driver completing many stops in time-pressured, sometimes low-connectivity conditions. Their goal is to complete the route reliably without contacting dispatch or maintaining backups; their specific friction is losing access to remaining stops when the app crashes or the route cannot load offline.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** When RouteLogic crashes or connectivity drops, drivers can lose access to their remaining stops and must rely on dispatch calls, paper manifests, or screenshots to continue the route.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Drivers recover and complete routes inside RouteLogic instead of switching to manual backups or contacting dispatch. This should strengthen frontline adoption and user satisfaction, supporting enterprise retention and reducing churn risk; the research identifies renewal risk but does not quantify revenue impact.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** Percentage of disrupted routes where drivers regain access to their remaining stops in RouteLogic without contacting dispatch or using a manual backup.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Successful route completion rate must not decline. Also monitor route-loss incidents and route availability during connectivity interruptions
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** assess after a 4-week pilot, once baseline and pilot periods include enough drivers and disrupted routes for a meaningful comparison. Proceed to scale only if in-app recovery improves against baseline and successful route completion does not worsen
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on driver interview, that driver looses 20 minutes when the app crashes during the route, I believe that improving route access and recovery for frontline delivery drivers on high-volume or low-connectivity routes will increase the share of disrupted routes recovered in RouteLogic without dispatch contact or manual backups by at least 10 percentage points. I will protect the successful route completion rate, which must not decline, and make a go/no-go decision after a four-week pilot, comparing against a measured baseline; the 10-point target is a proposed threshold, not an existing benchmark.

## Finalized product hypothesis

> Based on [qual + quant evidence], I believe that [solving X] for [persona] will result in [outcome], as measured by a [X%] change in [success metric]. I will protect [guardrail metric] and make a go/no-go decision after [decision window].

## Success metrics

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| Route disruption rate — crashes or route/stop-list unavailability per 100 driver routes | North-star | Reduce versus baseline; set a numeric target after measuring current rates | Directly measures disruptions that interrupt access to the route or remaining stops. |
| Crash-free, route-available sessions | Leading indicator | Increase versus baseline, including on long routes and in low-connectivity conditions | Shows whether reliability is improving before the overall disruption rate shifts. |
| Successful route completion rate | Guardrail | No decline versus baseline | Ensures reliability changes don’t inadvertently reduce completed routes. |

