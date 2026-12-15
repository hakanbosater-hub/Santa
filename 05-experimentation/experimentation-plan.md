# Experimentation Plan (Module 5)

## Get your documents ready
- **From M3, your hypothesis sentence:** Simplifying delivery completion will increase successful proof-of-delivery submissions.
- **From M3, your primary success metric & guardrail metric:** Percentage of deliveries successfully completed and synchronized without manual intervention.
No lost delivery records, no increase in completion time, Core Dispatch CSAT ≥4.3/5.
- **From M4, the feature you scoped in your PRD this is what you're testing:** B6: Driver Alert Notifications: Deliver route changes directly to drivers, reducing calls and texts.
B11: One-Tap Delivery Completion: Replace the existing three-screen delivery recording process.
B12: Basic Offline Route Cache: Keep assigned stops accessible when connectivity is lost.

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** B11: One-Tap Delivery Completion. Replace the existing three-screen delivery completion workflow with a single confirmation action. The system records delivery status, timestamp, and delivery ID, then confirms successful submission.
- **Persona pull your M2 persona:** Delivery driver using RouteLogic to execute assigned routes, complete deliveries, and report delivery status.
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** Drivers using One-Tap Delivery Completion will complete more delivery stops entirely within RouteLogic, reducing manual workarounds and dispatcher interventions.
- **Primary success metric the one number that defines success, from M3:** Percentage of eligible delivery stops successfully completed within RouteLogic without manual intervention. Target: at least 20% relative improvement compared with the control group.
- **Baseline rate today's rate of your primary metric, from your M3 data:** Baseline pending measurement. Establish the current completion rate using historical RouteLogic delivery events before experiment launch.
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** Delivery record integrity: at least 99.9% of submitted completion records must be correctly persisted, with no increase in duplicate or incorrect delivery confirmations compared with control.
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** 20% relative improvement over baseline. For example, if baseline completion is 70%, the minimum improvement worth detecting is 14 percentage points, reaching 84%.
- **Sample size per arm use the calculator in the builder, baseline + MDE:** Calculate using the builder with the verified baseline and MDE in percentage points, using 80% statistical power and 5% significance.
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** 50% control using the existing workflow and 50% treatment using One-Tap Delivery Completion. Run for at least two complete weekly operating cycles, extending until the required sample size is reached. Randomize by driver where operationally feasible.
- **Significance threshold p < 0.05 is standard, explain any deviation:** Two-sided p < 0.05, with 80% power. Ship only if the primary metric improves by at least the predefined MDE, the result is statistically significant, and guardrails remain within acceptable boundaries.

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** Drivers use the existing RouteLogic delivery completion workflow, requiring navigation through three screens to record a completed delivery. Drivers must manually progress through the steps before returning to their assigned route. This creates friction during high-volume delivery operations and may contribute to incomplete reporting, manual workarounds, and dispatcher interventions.

The control group retains the existing workflow, interface, and functionality throughout the experiment. Delivery completion events and manual interventions are measured to establish performance against the variant.
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** Introduce B11: One-Tap Delivery Completion, replacing the existing three-screen completion workflow with a single confirmation action.

Functional requirements:

Display a clearly identifiable "Complete Delivery" button on the active delivery screen.
Allow drivers to confirm completion with one tap.
Automatically capture delivery ID, completion timestamp, and delivery status.
Persist the completion record using the existing backend services.
Display immediate confirmation when the completion is successfully recorded.
Return the driver to the assigned route without additional navigation.

All other RouteLogic functionality remains unchanged. The experiment isolates the impact of reducing delivery completion interactions from three screens to one action.
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:** Both experiment groups use the same RouteLogic application version, backend services, route planning algorithms, delivery assignments, and data synchronization mechanisms.

The following remain unchanged:

Route optimization and route recommendations.
Driver notifications and alerts (B6).
Offline route caching functionality (B12).
Driver onboarding and training.
Delivery status definitions and validation rules.
Dispatcher interfaces and operational workflows.
Authentication and user permissions.
Delivery event tracking and analytics.

Both groups operate under comparable delivery conditions. The only intentional difference is the delivery completion interface: the existing three-screen workflow versus One-Tap Delivery Completion.

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** I believe that introducing B11: One-Tap Delivery Completion for RouteLogic delivery drivers will increase the percentage of delivery stops successfully completed within the application without manual intervention.

We expect a minimum 20% relative improvement in successful in-app delivery completion compared with the existing three-screen workflow, measured over a minimum of two complete weekly operating cycles and until the required sample size is reached.

We will protect delivery record integrity throughout the experiment, maintaining at least 99.9% correctly persisted completion records, with no increase in duplicate or incorrect delivery confirmations.
- **Your shipping criteria (filled in):** SHIP: We will approve B11: One-Tap Delivery Completion for broader rollout if the successful in-app delivery completion rate improves by at least 20% relative to the control group, with statistical significance (p < 0.05), and delivery record integrity remains at or above 99.9%, without increased duplicate or incorrect confirmations.

ITERATE: If the improvement is positive but below the 20% relative target, or results are statistically inconclusive, we will investigate usability issues, refine the workflow, and conduct another experiment.

KILL: If the primary metric shows no meaningful improvement or declines, or delivery record integrity falls below 99.9%, we will stop the rollout and reassess the solution.

READ DATE: Results will be evaluated after at least two complete weekly operating cycles and once the predefined sample size has been reached. The evaluation date will be established before the experiment begins. No early shipping decision will be made based on interim results.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** The hardest parameter was defining the baseline completion rate and Minimum Detectable Effect (MDE).

Our existing research highlights significant driver dissatisfaction, including a Driver Reporting CSAT of 1.1/5, but does not establish the percentage of deliveries successfully completed within RouteLogic.

Without this baseline, we cannot calculate a reliable sample size or determine whether a 20% relative improvement is realistically detectable.

This did not change the underlying product hypothesis, but it made the experiment more precise. Instead of assuming that a simpler workflow improves driver satisfaction, we will measure whether it produces a statistically significant increase in successful in-app delivery completion.

Before launching, we must establish the baseline using actual delivery-event data and confirm the required sample size.

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md`, part of your submission.
> Do the lab in the **Module 5 · Lab Guide** (linked from the Module 5 deck), then click **Copy as Markdown** and paste over this file, or click **Download .md** and upload the file here. Commit it either way.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

_
