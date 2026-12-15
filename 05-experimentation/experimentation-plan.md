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
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** 20% relative improvement in successful in-app delivery completion compared with baseline. The equivalent absolute percentage-point improvement will be calculated once the baseline is established and used in the sample-size calculator.
- **Sample size per arm use the calculator in the builder, baseline + MDE:** Calculate using the builder with the verified baseline and MDE in percentage points, using 80% statistical power and 5% significance.
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** 50/50 allocation between Control A and Variant B, randomized by driver. The experiment will run for a fixed, predefined duration covering at least two complete weekly operating cycles. The final duration and read date will be established before launch based on the required sample size and expected delivery volume.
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
- **Your shipping criteria (filled in):** SHIP: Approve broader rollout if successful in-app delivery completion improves by at least 20% relative to control, with statistical significance (p < 0.05), while maintaining delivery record integrity ≥99.9% and no increase in duplicate or incorrect confirmations.

ITERATE: If results are positive but below the target, or statistically inconclusive, investigate usability issues and conduct another experiment.

KILL: Stop rollout if the experiment demonstrates no meaningful improvement, a negative effect, or unacceptable delivery record integrity.

READ DATE: Evaluate results at the predefined experiment end date, after the required sample size has been collected. No early shipping decision based on interim results.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** The hardest parameter was defining the baseline completion rate and Minimum Detectable Effect (MDE).

Our existing research highlights significant driver dissatisfaction, including a Driver Reporting CSAT of 1.1/5, but does not establish the percentage of deliveries successfully completed within RouteLogic.

Without this baseline, we cannot calculate a reliable sample size or determine whether a 20% relative improvement is realistically detectable.

This did not change the underlying product hypothesis, but it made the experiment more precise. Instead of assuming that a simpler workflow improves driver satisfaction, we will measure whether it produces a statistically significant increase in successful in-app delivery completion.

Before launching, we must establish the baseline using actual delivery-event data and confirm the required sample size.
