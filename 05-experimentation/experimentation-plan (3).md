# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | Driver Alert Notifications |
| Persona | Dispatch coordinators |
| Expected outcome | Coordinators chase fewer reroutes outside RouteLogic, because they can see the driver confirmed in the app. |
| Primary success metric | Share of reroutes where the coordinator contacts that driver about that reroute outside RouteLogic (WhatsApp, phone, text) within 15 min of sending. |
| Baseline rate | Measured in a 1-week pre-period before launch (currently assumed to be about 100%). |
| Guardrail metric | Coordinator CSAT for Core Dispatch |
| Guardrail boundary | If the test group's CSAT falls below 4.1, pause the test and investigate before continuing. Guardrails are checked weekly. |
| Second guardrail | Reroute execution rate (no more than 2 points below control) |
| Minimum Detectable Effect | a 25% relative reduction. |
| Sample size per arm | 45 |
| Traffic split | 50/50 |
| Test duration | Measure the baseline for 1 week, run the test for 4 weeks, and report weeks 3–4 separately, with one 2-week extension allowed only if the result is borderline. |
| Significance threshold | 5% |

## Control vs. Variant
- **Control (A):** The coordinator sends a reroute from the Live Dispatch Board, and nothing comes back. Coordinators lose 31 min/day to manual workarounds, up from about 9 (3.4x).
- **Variant (B):** The change is that reroutes now get a driver confirmation, and the coordinator can see in RouteLogic.
- **Held constant (isolation check):** Coordinators from the same pilot accounts, randomized 50/50 and stratified by account, shift and pre-period reroute volume. No driver serves coordinators in both arms. Balance is checked on pre-period data before launch. The Live Dispatch Board and the reroute-sending flow are the same in both arms. The only addition in the variant is the driver confirmation status.

## Hypothesis
> I believe that Driver Alert Notifications for Dispatch coordinators will result in Coordinators chase fewer reroutes outside RouteLogic, because they can see the driver confirmed in the app., as measured by a a 25% relative reduction. change in Share of reroutes where the coordinator contacts that driver about that reroute outside RouteLogic (WhatsApp, phone, text) within 15 min of sending. within Measure the baseline for 1 week, run the test for 4 weeks, and report weeks 3–4 separately, with one 2-week extension allowed only if the result is borderline.. We will protect Coordinator CSAT for Core Dispatch throughout the test.

## Shipping criteria
> We will **ship** if Share of reroutes where the coordinator contacts that driver about that reroute outside RouteLogic (WhatsApp, phone, text) within 15 min of sending. improves by ≥ a 25% relative reduction. at 5% and Coordinator CSAT for Core Dispatch does not reach If the test group's CSAT falls below 4.1, pause the test and investigate before continuing. Guardrails are checked weekly. after Measure the baseline for 1 week, run the test for 4 weeks, and report weeks 3–4 separately, with one 2-week extension allowed only if the result is borderline..
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of Measure the baseline for 1 week, run the test for 4 weeks, and report weeks 3–4 separately, with one 2-week extension allowed only if the result is borderline., no results reviewed before this date.
