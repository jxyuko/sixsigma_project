# TASER-EV Roadmap

**Read this first.** This is the single source of truth for *how* we build the TASER-EV simulator:
what it does, the model and approach, assumptions, equations, how we evaluate it, code layout,
build order and data issues.

**Update rule:** every commit that changes the method, an assumption, a number, or the code
structure also updates this file and adds one line to the [Changelog](#15-changelog). If code and
roadmap disagree, fix one of them in the same commit. Earlier versions are kept in
`docs/roadmap_history/`.

Status tags: `[DECIDED]`, `[DEFAULT]` (our working choice, can still change), `[TODO]` (needs a
source or data), `[LATER]` (possible extension, not planned now).

**Current design (v4, 2026-11-14):** one user-facing simulator for supplier selection, built and
tested on the team's component library, using the course's exponential estimate and chi-square
confidence bounds (after the instructors' feedback), with the report analyses kept apart in
`analysis/`. Earlier designs (v1 Modes 1–2, v2 with Mode 3, v3 with Monte Carlo Gamma draws) are in
`docs/roadmap_history/`; the v3 code is git tag `v1-gamma-model`.

Contents:
1. [Research question](#1-research-question) |
2. [What the simulator does](#2-what-the-simulator-does) |
3. [Model / approach](#3-model--approach) |
4. [Component library](#4-component-library) |
5. [Inputs and outputs](#5-inputs-and-outputs) |
6. [Assumptions](#6-assumptions) |
7. [Equations](#7-equations) |
8. [Calculation engine](#8-calculation-engine) |
9. [Preliminary Results](#9-preliminary-results) |
10. [Warranty exposure, cost and Financial Impacts](#10-warranty-exposure-cost-and-financial-impacts) |
11. [Evaluating the simulator](#11-evaluating-the-simulator) |
12. [Code architecture](#12-code-architecture) |
13. [Build order](#13-build-order) |
14. [Data issues](#14-data-issues) |
15. [Changelog](#15-changelog)

---

## 1. Research question

> How can accelerated-life test results and thermal operating conditions for different automotive
> electronic components be translated to a common reliability basis, to estimate expected life
> under user-defined operating conditions and enable meaningful comparison?

**Unit of observation:** one EV electronic component from one supplier, under one defined
operating condition.

## 2. What the simulator does

TASER-EV is an accelerated-life reliability simulator for a **vehicle maker choosing between
suppliers**. We developed it for this project; it is not taken from the literature, but every step is
a standard method we cite: the Arrhenius model (E2), the course's exponential estimate and
chi-square confidence bounds (E4; Tobias & Trindade 2003, ch. 3; Recitation 12), the Arrhenius
average temperature for profiles (E6; Tencer et al. 2004) and the series system (E8). Figure 0
(`reports/preliminary_results/figures/figure0_flowchart.png`) shows how it is used.

The user enters candidate parts for any of the six component **slots** (ECU MCU, BMS AFE, digital
isolator, temperature sensor, gate driver, current sensor), each from that supplier's reliability
report, plus their own operating temperature and how long the part must work. The simulator puts
every candidate's accelerated-life test on that one condition, *with its uncertainty*, and compares
them. Engine: `select()` in `functions/candidates.py`; program: `code/02_run_simulator.py`.

```
inputs:  operating temperature, or the band min-max the part runs across  +  mission hours  +  target R
         (required confidence is fixed at 95%, A13)
         + per slot (any of the six; skipped slots are left out of the system): any number of
           candidates, each with EITHER raw HTOL data (test temperature, hours, sample size, failures;
           one or several test groups)
           OR a report summary (FIT or MTTF/MTBF, the temperature and confidence it refers to,
           failures), plus Ea if the report states one
         + optional (defaults in brackets): target [0.999], vehicles [1,000], cost of one warranty
           replacement [the part's unit price], warranty hours [the mission hours], each candidate's
           unit price [Sheet2 average for its slot], Ea [0.7 eV, or a 0.5–0.9 eV range by Monte Carlo]
              │
              ▼
per candidate:   AF, FIT, MTTF, B0.1, R(mission): estimate + 95% CI (E4); 95% maximum failure rate
                 and lower bound on R(mission); meets target (yes/no); rank in its slot; unit price,
                 warranty failures, warranty cost, purchase cost and total cost (estimate + 95% CI)
combinations:    every pick of one candidate per entered slot, ranked by estimated system FIT, with
                 system R(mission), lower bound, meets target, warranty failures, warranty cost, total
                 cost and total cost vs the most reliable one; plus the lowest-cost combination
output order:    SUMMARY: the condition and settings; then BEST COMBINATIONS, three picks, each with
                          system FIT (estimate; every part at its 2.5th / 97.5th percentile), failures
                          per 1,000, meets target (95% maximum vs the target FIT), worst case at the band's
                          maximum, the Ea range if chosen, and total cost:
                            most reliable  = lowest estimated system failure rate
                            safest         = lowest 95% maximum system failure rate
                            cheapest       = lowest total cost AMONG combinations that meet the target
                                             (none if no combination meets it)
                          then the best part in each slot (team decision 2026-11-16)
                 ALL CANDIDATES: one row per candidate: FIT (2.5th–97.5th %, "0*" marks a zero lower
                          bound), failures per 1,000, meets target, unit price
                 DETAILS (--details): R(mission), its 95% lower bound and B0.1 of the best combinations,
                          and every candidate's AF, FIT, the supplier-style 60% upper bound FIT
                          (comparable with datasheets; for the report discussion), MTTF, B0.1 and R
                 CSV (always): every candidate and every combination with all columns
note:            only operation above 150 °C (AEC-Q100 Grade 0) gets an informational note
```

**Why the user's report data, not a warranty:** a supplier warranty is a commercial promise
(period, remedy, exclusions such as use beyond datasheet ratings). It contains no test temperature,
sample size, failures or Ea, so it cannot put suppliers on a common basis. The **warranty exposure**
the simulator reports is the vehicle maker's own: expected failures and cost over *their* warranty
(E12, Section 10), computed from each candidate's reliability.

**The component library is not a user option** (team decision 2026-10-31). The team's
`parameter_table.xlsx` (Section 4) is what we used to **build and test** the simulator: it sets the
default Ea (A12), supplies real candidates for the Preliminary Results (Section 9), and is the data
for validation (Section 11).

**`[LATER]`:** quantity per slot (A10) and a web front end that calls the same `select()`.

## 3. Model / approach

**The problem.** Suppliers report reliability from High Temperature Operating Life (HTOL) tests
run at different stress temperatures, sample sizes, test lengths and confidence levels. They then
quote a FIT at their own reference use temperature, usually 55 °C. An engineer whose part runs at
85 °C in an inverter can't use those numbers directly. Nor can they compare a TI part to an Analog
Devices part, because the two FITs weren't produced on the same basis. Our check of the collected
data confirms it: several published FIT values can't be reproduced from the supplier's own test
parameters (Section 14).

TASER-EV therefore **doesn't use the published FIT as its input**. For every part it stores the
raw test parameters (sample size n, test duration T, stress temperature T_test, failures r,
activation energy Ea), **calculates** every reliability parameter from them (Table 0 lists the
calculated values next to the published ones, and the calculated values are the ones used), and
rebuilds the reliability through five layers. Every part goes through the same layers, so the
outputs are on a common basis.

**Method v4 (instructors' feedback, 2026-11-14).** The professor and the TA asked us to use the
exponential distribution with the course's estimation directly from test duration, sample size and
failures, to give upper and lower bounds on λ, to rerun the cost results at the 2.5th and 97.5th
percentile failure rates, to try the lognormal and Weibull, to present sensitivity analyses in one
table with one baseline setting, to add a flowchart, and to study how much data supplier
comparisons need. Our earlier "Gamma(f + 1, D)" draws were the same chi-square bounds written as a
Bayesian posterior, which is outside the course; v4 states everything with the course's methods
and drops the Monte Carlo draws, priors and posteriors. The v3 design is in
`docs/roadmap_history/ROADMAP_v3_2026-11-14.md` and git tag `v1-gamma-model`.

**Layer 1 – Evidence: each test is an amount of evidence, not a quality score (E3–E4).**
- A test of n units for T hours with r failures is, under a constant failure rate (exponential life,
  A1), *exactly* "n·T device-hours with r failures". Nothing else in the test matters for the rate.
- Point estimate λ̂ = r / D (D = device-hours at the use condition). Most tests saw **zero
  failures**, where r / D = 0 is unrealistic; the course's 50% zero-failure estimate −ln(0.5)/D =
  0.693/D is used instead (Recitation 12).
- 95% confidence interval from the chi-square k-factors (time-censored, Type I): upper
  χ²(0.975; 2r + 2)/(2D), lower χ²(0.025; 2r)/(2D), which is **0 when r = 0** (zero failures cannot
  rule out a rate of 0). The one-sided 95% upper bound χ²(0.95; 2r + 2)/(2D) is the course's
  "maximum failure rate" (E18), and its 60% version is the bound suppliers publish.
- Zero failures in 7,000 units and zero in 100,000 units are not "bad part" vs "good part"; they are
  **weak vs strong evidence**: the interval is wide for the first and narrow for the second.

**Layer 2 – Physics: from test temperature to the user's temperature (E1–E2, E6).**
- HTOL tests speed up thermally activated failure mechanisms. The Arrhenius model says their rate
  scales with exp(−Ea/kT), so one hour at T_test does the damage of AF hours at the use
  temperature.
- The simulator computes AF separately for every part, because each was tested at its own
  temperature: 125 °C for most, 150 °C for the Renesas RH850.
- **Dynamic AF.** Vehicles don't run at one temperature. Following the Research Design (Tencer et
  al., 2004), the user can give a profile: temperatures and the fraction of time at each.
  - The simulator averages the **failure rates** over the profile, not the temperatures or the AFs.
  - For a 50/30/20% profile at 40/70/105 °C, the mean temperature (62 °C) gives AF = 46.3, but the
    correct rate-averaged AF is 12.3: averaging temperatures would overstate life almost four-fold.
- **Ea** is 0.7 eV, the value every report in our library assumes (A2); 0.5 and 0.9 eV are rows of
  the sensitivity table.

**Layer 3 – Mission: what time period matters.** Failure rates are per operating hour, so the
user states the mission in operating hours. The report's case study uses 2,920 h, the team's
whole-system warranty converted to powered-on hours (8 years × 1 h/day, A7).

**Layer 4 – System: series block diagram (E7–E9).**
- Each selected component is a single point of failure in the battery/inverter chain, so a
  combination of candidates is a **series system**: the system rate is the sum of the parts' rates
  and R_sys(t) = e^(−λ_sys·t). Slots the user leaves empty are left out.
- The **baseline** sums the parts' estimates. The professor's uncertainty layer reruns everything
  with every part at its 2.5th and at its 97.5th percentile failure rate (a deliberately wide
  scenario range, not a 95% CI of the sum).

**Layer 5 – Requirement and comparison (E17–E21).**
- **Requirement:** a part or system "meets the target" if the R(mission) given by its 95% maximum
  failure rate is at least the target (A13; for a system, the sum of the parts' 95% bounds, which is
  conservative). The same test gives the maximum demonstrated temperature (E20).
- **Comparison:** candidates are ranked by their estimates; whether a difference is real is the
  exact two-rate test (E21), and how much data that test needs is Section 9c (E27–E29).
- **Warranty exposure and cost:** expected failures and cost per 1,000 vehicles, and total cost
  with the purchase price (Section 10).

**Other life distributions (E24–E26, A16; internal, team decision 2026-11-16).** The simulator can run
the lognormal and Weibull (`select(..., life_model=...)`); `code/03_compare_life_models.py` runs all of them
on the same inputs for the team, and users see the exponential. Each is fitted to the same test evidence,
with a shape from the literature because zero-failure tests cannot estimate one and the course gives no
semiconductor values (SEMATECH 2000: lognormal σ ≈ 0.5 wear-out, ≈ 1.5 defects; β = 1.2/σ). The reason to
keep the exponential as final is Lesson 12: it needs only "a nearly constant failure rate over the time we
care about" and is "also fine when we only need the AFR for a period"; SEMATECH adds that it works with few
or zero failures. The data cannot pick a model by fit (no failure times), and comparing with published FITs
would be circular (suppliers computed them with the exponential), so the comparison asks whether the
decision changes. First result (library parts, 55 °C, 2,920 h): the cheapest pick meeting the target is the
same under all five models; the most reliable and safest picks differ only in the ECU MCU (C2000 under the
exponential and Weibull β 0.8; RH850 under the lognormal and Weibull β 2.4, because its 150 °C test gives it
the longest equivalent test time); every pick meets the target under every model. The Lesson 12B chi-square goodness-of-fit test needs
observed failure times, which zero-failure HTOL tests do not have, so the distribution cannot be
tested from our data.

**Evaluation (Section 11).** Beyond the verification tests (11a, including every Recitation 12
worked example), we compare the calculated values with:
1. **Supplier results:** the FIT, MTBF and AF published in our parameter table. These values are
   **never model inputs**; they only check the calculation (11b).
2. **A known-truth coverage study:** synthetic suppliers with a true failure rate we set, used to
   check that the 95% intervals contain the truth at least 95% of the time (11e).

Because only thermally activated mechanisms are modelled (A8), the simulator is expected to predict
*fewer* failures than the field; this is stated as a limitation.

**How this answers the research question.**
- Layers 1–2 put accelerated-life data from different suppliers onto a **common basis**: the same
  temperature or profile, the same statistical treatment, the same equations.
- Layers 3–4 turn that into the life and reliability an engineer decides with, for one part or a
  whole system.
- Layer 5 checks the user's requirement and makes comparisons **meaningful** by testing whether a
  difference is real and saying how much test data a real comparison would need.
- The evaluation shows how far the numbers can be trusted against the real world.

## 4. Component library

`data/components.csv` holds one row per part, built from `data/raw/parameter_table.xlsx` by
`code/01_clean_data.py`. **`data/codebook.md` is the authoritative column list.** It has 19 parts:
17 usable, and 2 excluded because a required test parameter is blank in the raw table.

| Slot | Library parts (supplier, part) | Notes |
|---|---|---|
| ECU MCU | TI C2000 (F280049 / F280039 / F280025 / F2800157); Renesas RH850 (R7F701xxxx) | The 4 TI parts share one dataset, as do the 5 Renesas parts (A9). RH850 data issue, see Section 14 |
| BMS AFE | TI BQ79656-Q1; ADI LTC6811-1; Renesas ISL78714 | LTC6811 data issue. **ISL78714 not usable: failures blank** |
| Digital isolator | TI ISO7741-Q1; ADI ADuM141E | ADuM141E had **f = 1** failure |
| Temperature sensor | TI TMP4719-Q1; ADI MAX31730 | **MAX31730 not usable: sample size blank** |
| Gate driver | TI UCC21750-Q1; ADI ADuM4135 | Typed "ASUM4135" in the raw table |
| Current sensor | TI TMCS1101-Q1 | Only one supplier so far |

Key library columns (full list in `data/codebook.md`):

| Column | Symbol | Unit | Meaning |
|---|---|---|---|
| slot | | | One of the six component slots |
| supplier, part, raw_part, family | | | Manufacturer, part number, the raw-table spelling, and the shared qualification family (A9) |
| test_temp_c | T_test | °C | HTOL stress (junction) temperature |
| test_hours | t | h | Test duration per device |
| sample_size | n | devices | Units on test (may be pooled units; A6) |
| failures | f | count | Failures observed |
| ea_ev | Ea | eV | Activation energy the supplier assumed |
| unit_price_usd, price_part | | USD | Price-sheet price and which part number it came from (the simulator prices candidates from `data/prices.csv`, A14) |
| source | | | Bibliography number; report URL `[TODO]` |
| usable | | bool | All of T_test, t, n, f, Ea present |
| flag | | | Data-quality notes (Section 14) |

**The model reads only test data.** Manufacturer-published FITs, MTBFs and their reference
conditions, the team's verification of them, and our FIT calculated at the same conditions are
stored separately in `data/reference/published_fit.csv` and `data/reference/fit_verification.csv`.
They are **never model inputs** (team decision 2026-10-30); they are used only to validate the
simulator (11b, team decision 2026-10-31).

### 4b. Hypothetical suppliers (C5 in `docs/model_changes.md`)

Only the TI rows are model data (A20), so the choice among many suppliers is shown with **hypothetical
suppliers** generated from the TI parts, each with a true FIT that we set (a known truth).
`functions/hypothetical.py`; files written by `code/04_make_hypothetical_suppliers.py` (seed 5300):
- `data/examples/hypothetical_suppliers.csv`: 3 per slot (HYP-MCU-A … HYP-CUR-C), simulator input;
- `data/examples/ti_and_hypothetical.csv`: the same plus one real TI part per slot (4 per slot, 4,096
  combinations), the demo file;
- `data/reference/hypothetical_truth.csv`: their true FIT, for evaluation only, never an input.

Per slot: (1) anchor = the TI part's estimate at 55 °C (E4); (2) a population of 10,000 suppliers with
true FIT from E32 (A21); (3) each gets a realistic HTOL design (A22); (4) failures from E33; (5) one supplier
drawn from each third of the population by true FIT (better, similar, worse than TI), letters shuffled.
(6) a unit price from the slot's Sheet2 price range (A24). Every row is labelled "Hypothetical" and its `source`
says it is not real data. The truth is stored at 55 °C (`fit_true_55c`); `true_fit_at()` moves it to any condition.

**First result (seed 5300, 55 °C, 2,920 h):** every true FIT is inside its 95% interval, but the estimate
picks the truly best hypothetical supplier in only 2 of 6 slots. Most tests see zero failures, and a
zero-failure estimate (0.693/D) measures how much testing was done, not how good the part is. So the
ranking must report whether the tests can tell suppliers apart (M2 likelihood ratio test, C6).

**Out of scope:** mechanical parts, ICE vehicles, software failures, and failure mechanisms that
aren't thermally activated.

## 5. Inputs and outputs

### User inputs (the simulator, `code/02_run_simulator.py`)

| Input | Required? | Default | Notes |
|---|---|---|---|
| Operating temperature, or a band min–max the part runs across (time spread evenly) | **required** | | One temperature, or a band (E6); a band also reports the worst case at its maximum (team decision 2026-11-15) |
| Mission hours: how long the part must work at that condition | optional | 2,920 h | 8-year EV battery warranty × 1 powered-on h/day (A7); sets R(mission) and the requirement (E17) |
| Parts per vehicle for each candidate | optional | 1 | A10; asked for each candidate, or a `qty_per_vehicle` column (may differ within a slot); `--qty "Gate driver=6"` fills blank rows of a slot |
| Candidates: for each slot of interest, any number, each with a name and its report's test temperature | **required** (≥ 1) | | Skipped slots are left out of the system |
| Each candidate's evidence: test hours + sample size + failures, **or** a FIT, **or** an MTTF/MTBF | **required** | failures 0 | Summary forms also take the temperature [test temperature] and confidence level [60%] they are stated at (A11, E15) |
| Target reliability over the mission | optional | 0.999 | Confidence fixed at 95% (A13) |
| Vehicles, for warranty exposure | optional | 1,000 | A14 |
| Cost of one warranty replacement | optional | the part's unit price | The failed part is replaced (A14) |
| Warranty period in operating hours | optional | the mission hours | |
| Candidate unit price | optional | Sheet2 average for its slot | A14 |
| Activation energy Ea | optional | 0.7 eV, or the range 0.5–0.9 eV (Monte Carlo, shared or separate per part) | A2, A12; a stated Ea is always used as given |
| Test groups per candidate | optional | 1 | Several HTOL groups at different temperatures/sizes (E3) |

### Outputs

Summary first, then a key table, then details (Section 2). Every number is an estimate with its
95% CI (E4) unless it is a bound or a yes/no.

| Level | Output | Equation |
|---|---|---|
| Candidate | AF to the user's condition, FIT, MTTF, B0.1, R(mission) | E2–E7, E9 |
| Candidate, requirement | 95% maximum FIT, 95% lower bound on R(mission), meets target (for the q parts per vehicle) | E17, E18, A10 |
| Candidate, comparison | reliability tier and verdict ("not enough test data to rank", "significantly less reliable than …"); `rank_in_slot` (by the estimate) kept only for internal analyses | E34, E21 |
| Candidate, money | unit price, warranty failures, warranty cost, purchase cost, total cost | E12, A14 |
| System (each combination) | system FIT = Σ q λ, R(mission), B0.1 (estimate and bound scenarios), lower bound, meets target | E8, E9, E17 |
| Notes | condition above 150 °C; condition above a part's test temperature (extrapolated, AF < 1); test smaller than one AEC-Q100 lot (77 × 1,000 h); report FIT/MTTF without a confidence level (60% assumed) | A11 |
| System, money | warranty failures, warranty cost, total cost, total cost vs the most reliable system; lowest-cost system | E12, A14 |
| Decision (shown first) | recommended combination and why; its gap to the lowest-estimate combination (failures, cost) and whether that gap is significant; one verdict per slot ("all tied: cost decides" or who is significantly better) | A23, E34–E35 |

### 5b. Input check (A25)

`functions/input_checks.py`, run by `select()` before anything is calculated. Each entry is `used`,
`used with warning` or `excluded`, with the reasons; the summary shows an INPUT CHECK block and every run saves
`<run>_input_check.csv`. On the real reference rows (`data/examples/input_check_demo.csv`) it finds by itself
what the team found by hand in Section 14: RH850 14,000×, LTC6811-1 107× (and FIT vs MTBF 206×), ADuM141E 45×,
ADuM4135 30× "reported differently"; ISL78714 and MAX31730 fall back to their published FIT. TI passes clean.

## 6. Assumptions

Each assumption has an ID so code comments and the report can cite it.

| ID | Assumption | Why it's reasonable / what it costs us | Status |
|---|---|---|---|
| A1 | **Constant failure rate (exponential life)** over the period of interest: the baseline. | Zero-failure HTOL data can't identify a Weibull or lognormal shape. FIT is by definition a constant rate, constant hazard is the convention for the useful-life region (Lesson 12), and SEMATECH (2000, p. 29) notes the exponential "works well if there are very few or zero failures". Infant mortality is removed by AEC-Q100 screening. The lognormal and Weibull are sensitivity rows (A16). Reconsidered 2026-12-03 (lognormal is common for semiconductor failure mechanisms): kept, because with zero failures the lognormal's answer is set by the assumed σ (TI C2000 at 55 °C, 2,920 h: exponential 4.7 FIT, lognormal σ 1.5 0.0045 FIT, σ 0.5 5 × 10⁻¹⁸ FIT), and the exponential is the conservative choice when the mission is shorter than the equivalent test time. The lognormal and Weibull become a visible model check (does the pick change?), and the hypothetical suppliers will test the exponential against lognormal truth. | `[DECIDED]` (professor's feedback, 2026-11-14; reconfirmed by the team, 2026-12-03) |
| A2 | **Arrhenius acceleration; Ea = 0.7 eV by default, or a range 0.5–0.9 eV at the user's choice.** With the range, a Monte Carlo draws Ea ~ triangular(0.5, 0.7, 0.9) (5,000 draws, seed 5300), one draw shared by all parts unless the user picks a separate draw per part, and reports the 2.5th–97.5th percentile of the estimate over the draws, a full range (Ea plus the rate's 95% bounds), and whether the target still holds at the unfavourable end. | 0.7 eV is every supplier's assumption in our library. The 0.5–0.9 range spans common thermally activated mechanisms. Ea is not data, so its range is propagated by simulation rather than estimated. At 55 °C (125 °C tests) it changes λ̂ 12× across the range, at 85 °C 3.7×, at the test temperature not at all, so it is the largest uncertainty at normal vehicle temperatures. | `[DECIDED]` (2026-11-15). Sources: Blish & Durrant, *Semiconductor Device Reliability Failure Models*, International SEMATECH #00053955A-XFR (2000): electromigration 0.5–0.6 eV (Al, Al-Si) and 0.7–0.9 eV (Al-Cu), corrosion 0.7–0.8 eV, stress migration 0.55 eV; Vigrass, *Calculation of Semiconductor Failure Rates*, Intersil/Renesas application note: 0.7 eV assumed for an unknown mechanism. |
| A3 | **T_op is the component junction temperature.** The user gives one temperature, or a band T_min–T_max the part runs across with its time spread evenly (team decision 2026-11-15, replacing typed-in profiles); the estimate at T_max is reported as a worst case. | The Arrhenius AF is defined at the junction. Rates are averaged over the band (E6), following Tencer et al. (2004), so hot hours count more. | `[DECIDED]` |
| A4 | **Series system with independent failures.** | Every selected component is a single point of failure. Independence is standard without common-cause data. It's slightly optimistic if one thermal event hits several parts. | `[DECIDED]` |
| A5 | **Failure rate from the test: the course's exponential estimate and chi-square bounds** (E4): λ̂ = r/D, or 0.693/D with zero failures (the 50% zero-failure estimate); 95% CI from the k-factors, with a lower bound of 0 when r = 0. | The course method (Recitation 12; Tobias & Trindade 2003, ch. 3), estimated directly from test duration, sample size and failures, as the professor asked. It reproduces the supplier convention (60% bound) exactly. A positive zero-failure lower bound was tried and rejected: it covers the truth only 81% of the time (11e). v3's Gamma draws were the same bounds written as a Bayesian posterior, outside the course. | `[DECIDED]` (2026-11-14) |
| A6 | **Sample size × test hours = device-hours at T_test**, using the supplier's pooled sample size where one is given. | It's the only number published. TI's FIT reproduces exactly under this reading. | `[DEFAULT]` |
| A7 | **Warranty period in operating hours: one value for the whole system.** 8 years × 365 days × 1 powered-on hour per day = **2,920 h** (`DEFAULT_WARRANTY_HOURS` in `functions/reliability.py`). Every slot is treated as powered for the same hours, including the BMS parts that may also run while charging. | Failure rates are per operating hour, but warranties are stated in years and miles. One system value keeps the comparison simple. It is the mission used in the report's case study (Section 9). Parts powered longer (e.g. the BMS during charging) make this optimistic; the sensitivity (½ / ×2, Section 9) shows how much it matters. | `[DECIDED]` (team, 2026-10-31). Source for 1 h/day: Hungund & Steinbach, *American Driving Survey: 2024*, AAA Foundation for Traffic Safety (Dec. 2025): U.S. drivers average 60.4 minutes of driving per day. The 8 years: the federal EV/PHEV high-voltage battery warranty, 8 years or 80,000 miles (Clean Air Act Section 207(i)(2), model year 2027+; U.S. DOE Alternative Fuels Data Center, afdc.energy.gov/laws/14222). For comparison, TI designs automotive parts specified above 105 °C T_J for an "AEC-Q100 mission profile of 15 years on with ~12% duty cycle" (TI SPRABX4C, *Calculating Useful Lifetimes of Embedded Processors*, rev. Oct. 2026), about 15,800 powered-on hours: a design life, not a warranty (docs/report_draft_notes.md). |
| A8 | **Only thermally activated failure mechanisms** are modelled. | HTOL only accelerates these. Cycling, vibration and humidity would add failures, so our life is an upper bound on field life, and we expect to under-predict field failure rates (stated as a limitation). | `[DECIDED]` |
| A9 | **Parts in one qualification family share data**: the 4 TI C2000 parts, and the 5 RH850 parts. | That's how the suppliers report it. | `[DECIDED]` |
| A10 | **Quantity per slot:** the user says how many of each candidate one vehicle uses (default 1). It may differ between candidates of a slot, so each candidate is its own case. A candidate's FIT, MTTF, R and B0.1 are for one part; its FIT per vehicle (q × FIT), failures, costs and target check count its q parts; candidates of a slot are ranked by FIT per vehicle, so the ranking agrees with the combinations; a combination's rate is λ_sys = Σ q_i λ_i (E8). Warranty failures of a part are N q (1 − e^(−λ t_w)), purchase N q × price (E12). | A traction inverter has ~6 gate drivers and a pack many BMS AFEs, so quantity 1 understates the system rate and the cost. The quantities are the user's (vehicle design), not ours. | `[DECIDED]` (team, 2026-11-17) |
| A11 | **Report summaries as input:** a supplier's FIT or MTTF is the chi-square bound (E4) at its stated temperature and confidence level, from its stated failures. Defaults when the report doesn't say: confidence 60%, failures 0, temperature = test temperature. | This is how suppliers compute published FIT (11b reproduces TI's values this way), so the summary can be turned back into test evidence (E15) and gets the same uncertainty treatment as raw data. | `[DEFAULT]` |
| A12 | **Activation energy for user candidates:** a value stated in the report is used as given. Otherwise the library ("training data") median Ea, 0.7 eV, because every library report assumes 0.7. | Uses the supplier's own physics when known, and the evidence in our dataset when not. | `[DEFAULT]` |
| A13 | **Required confidence is fixed at 95%.** A candidate meets the target only if the 95% lower confidence bound on R(mission), from the 95% maximum failure rate, is at least the target (E17, E18); a system uses the sum of its parts' bounds. | Team decision (2026-10-31): one standard for every comparison, matching the 95% intervals used everywhere else. | `[DECIDED]` **Target value 0.999 (team assumption, 2026-11-16):** at most 1,000 failures per million systems over the mission. Industry quotes field failures in ppm (single to triple digits by ~2000; suppliers pushed toward "zero defects", under 1 ppm), but no single official value exists. A system target under 1 ppm (R ≥ 0.999999, at most 0.342 FIT) was checked on the library parts at 55 °C, 2,920 h: no part and no combination can demonstrate it with 95% confidence (best part 1.1 ppm, best system 27.5 FIT ≈ 80 ppm), because zero-failure tests of this size cannot show rates that low. So 0.999 is kept, with the ppm sources in the report notes. |
| A14 | **Cost basis for warranty exposure:** exposure is reported per 1,000 vehicles unless the user gives a fleet size. A candidate's unit price is the user's, else the Sheet2 average for its slot (component type), whoever makes it (team decision 2026-11-16: every unpriced candidate of a slot costs the same, so users' parts from makers outside our library are priced like ours; a typed slot is matched ignoring case and spacing). Each warranty failure is a replacement of the failed component; its cost is the user's replacement cost, else the part's unit price. Total cost = purchase (vehicles × unit price) + expected warranty cost. | The user may not know fleet size or replacement cost. Per-1,000 figures are readable without them, and Sheet2 prices are sourced (distributor links). Pricing a replacement at the component's own price leaves out labour and logistics, so it understates the full warranty cost. | `[DECIDED]` (team, 2026-10-31) |
| A15 | **Prices of library candidates in the financial analysis** are the library's Sheet2 match: the exact part, an orderable variant, or a **family proxy** (C2000 priced as F2800157, RH850 as R7F7016843); TMCS1101 has none and uses the Sheet2 current-sensor average. | These are the only sourced prices in our data. The MCU proxy prices drive most of the purchase difference, so the purchase saving is stated as depending on them (Section 10). | `[DEFAULT]` |
| A16 | **Shapes for the lognormal and Weibull alternatives:** lognormal σ = 0.5 (wear-out) and 1.5 (defects); Weibull β = 1.2/σ = 2.4 and 0.8. Each test fixes the scale through its fraction failed at the equivalent test time T·AF (E24–E25). | Zero-failure tests can't estimate a shape. Source: Blish & Durrant, *Semiconductor Device Reliability Failure Models*, International SEMATECH #00053955A-XFR (2000), p. 29: "Typical sigma values are: ~0.5 for wearout; ~1.5 for defects", and β = 1.2/σ. Time scaling by AF assumes the same Arrhenius acceleration for every model. | `[DEFAULT]` |
| A17 | **Case-study quantities per vehicle** (rough draft): one 400 V pack of 96 cells in series and one three-phase traction inverter. ECU MCU 1; BMS AFE 96 ÷ cells per chip (BQ79656 16 → 6, LTC6811-1 12 → 8); digital isolator 2; temperature sensor 2; gate driver 6 (one per switch; TI TIDA-010025, NXP RDGD31603PHSEVM); current sensor 3 (one per phase; TI TIDA-00366). Prices: each part's Sheet2 price entered as the user's (A15). | All six slots with realistic counts; the AFE counts show why quantity belongs to each candidate (A10). MCU, isolator and temperature-sensor counts are team assumptions. | `[ASSUMPTION]` (team, 2026-11-17) |
| A18 | **Recall model:** a recall campaign is per part type, triggered once that part's field failures in one model year's fleet reach k. N = 100,000 vehicles; k = 10 (5 and 20 as sensitivity); fleets 10,000 and 500,000 as sensitivity. | A less reliable combination has more field failures, so a higher chance of a recall. No regulation sets a failure count for a recall, so k is an assumption shown at three values. | `[ASSUMPTION]` (team, 2026-11-17) |
| A19 | **Cost per recalled vehicle:** $440 base (NADA average recall repair reimbursement, quoted by WardsAuto), $205 low (Ford door-latch recall: $267 M / 1.3 M vehicles), $850 high (Atlas Copco whitepaper, total recall cost per vehicle). | A hardware fault needs a dealer repair (parts + labour); no primary source gives one figure, so the base sits inside a sourced range. | `[ASSUMPTION]` (team, 2026-11-17) |
| A20 | **Role of each library part:** only the TI rows (9 parts, all 6 slots) are the model's real data (`role = model`). The Renesas and ADI rows are `reference only`: kept, with the reason in their flag, to show why suppliers' reports can't be compared directly, but not used as candidates in results. The multi-supplier comparison uses hypothetical suppliers generated from the TI parts (planned). | The TI test data reproduces TI's published FITs (11b). The other rows lack parameters or state their FIT on a basis we can't recover (Section 14), so results built on them would rest on numbers we can't check. Replaces A17b (ADI parts as their published FIT, 2026-12-02, never committed). | `[DECIDED]` (team, 2026-12-03) |
| A21 | **Hypothetical suppliers' true FIT** (E32): lognormal around the TI part's estimate at 55 °C, with ln-scale sd s = ln(10)/1.96 = 1.17, so 95% of suppliers are within 10× better or worse than TI. | Qualified automotive parts of one function differ by about an order of magnitude; the published FITs in our table span 0.1–34 within a slot (Section 14, not trusted as values, used only for the order of magnitude). Centring on TI makes TI a typical supplier. | `[ASSUMPTION]` (team, 2026-12-03) |
| A22 | **Hypothetical suppliers' test designs:** AEC-Q100 qualification of 3 lots × 77 = 231 devices at 125 °C / 1,000 h (35%), 150 °C / 1,000 h (15%) or 150 °C / 408 h (10%); or pooled family data like TI's, 1,000–100,000 devices (log-uniform) at 125 °C / 1,000 h (40%). Ea 0.7 eV. | AEC-Q100 Table 2, test B1 (HTOL: Grade 1 125 °C 1,000 h or 150 °C 408 h; Grade 0 150 °C 1,000 h; 77 units × 3 lots). Pooled sizes span our TI rows (1,900–101,758). The weights are a team assumption. | `[ASSUMPTION]` (team, 2026-12-03) |
| A23 | **Recommended combination** (step 7): among the combinations that meet the target with 95% confidence and use only tier-1 parts (E34), the lowest estimated total cost (purchase + warranty); ties in cost go to the lowest 95% maximum. If no tier-1 combination meets the target, the cheapest that does; none if none does. The lowest-estimate, safest and cheapest picks stay as other views. | Ranking by the estimate ranks zero-failure tests by test size (C5). Reliability should decide only where the tests show a real difference (E34–E35); otherwise cost decides. | `[DECIDED]` (team, 2026-12-03) |
| A24 | **Hypothetical suppliers' prices:** uniform between the lowest and highest Sheet2 part price of the slot; current sensor (no Sheet2 part prices) 0.75–1.25 × its Sheet2 average. A separate random stream, so prices never change which suppliers are drawn. | Cost must be able to decide among tied suppliers (A23); the Sheet2 range is the only sourced price spread we have. | `[ASSUMPTION]` (team, 2026-12-03) |
| A25 | **Input check:** every entry is checked before the calculation; problems are reported all at once; unusable entries are excluded with the reason and the rest still run. Blank failures are never assumed to be 0. Test data and a published value more than 2× apart at the same temperature and confidence are flagged "reported differently" and the test data is used unless the entry sets `basis = published`; a FIT and MTTF more than 2× apart are flagged. Full list in `data/codebook.md`. | One bad row used to stop the whole run, and a blank failure count was silently read as 0. The 2× limit is the one Section 11b uses for "reproduced"; the ADI and RH850 rows are 30–14,000× apart. | `[DECIDED]` (team, 2026-12-03) |
| A26 | **Operating temperature per part** (dashboard): a candidate may carry its own operating temperature `op_temp_c`, which replaces the system condition for that candidate only (E36). Candidates of one slot are compared at their own temperatures; if they differ, a note says the comparison mixes the supplier with where the part sits. | Parts sit in different places in the vehicle (a gate driver on the inverter runs hotter than the ECU). Without `op_temp_c` every result is unchanged (tested bit-for-bit). | `[DECIDED]` (team, 2026-12-04; C10) |
| A27 | **Series or parallel slots** (dashboard): each slot is marked series or parallel, how that component is connected in the system circuit. The parallel slots form one parallel branch, in series with the series slots (E37). Only the system reliability changes; each part's rate, bounds, quantity, warranty replacements and cost do not. A branch of one slot behaves as series (noted). Several manufacturers in one slot are alternatives (scenarios), never parallel to each other. | The user knows how the vehicle's circuit is wired. With every slot in series (the default) every result is unchanged (tested bit-for-bit). Independence of failures as in A4. | `[DECIDED]` (team, 2026-12-04; C11) |
| A28 | **Cost of one field repair** (dashboard): $520 = 1.5 h dealer labour x $146/h (2025 dealer effective labour rate) + a $300 replacement module, rounded (docs/report_draft_notes.md, "For the final report"; agrees with NADA $440 and AlixPartners ~$500). The dashboard prices each warranty failure and each recalled vehicle at this cost unless the user enters a repair cost, and adds the expected recall cost (E30-E31; A18 trigger k = 10 in a model year of 100,000 vehicles) to the total cost, reported per 1,000 vehicles. The CLI and the report analyses keep the unit price and no recall unless asked (`select(..., recall=...)`). | The unit price (A14) leaves out labour and the module, so reliability changed the total by cents; recalls are where an unreliable part costs real money (team decision 2026-12-04). | `[ASSUMPTION]` (team, 2026-12-04) |
| A29 | **Hours powered per part** (dashboard): a candidate may carry `hours_powered`, the hours that part is powered during the vehicle's mission (default: the mission hours). The part's FIT stays per powered hour; at the vehicle level it acts as FIT × hours / mission (E39). Candidates of one slot with different hours get a note (the comparison then mixes supplier and use). No default other than the mission is assumed: the user enters any other value. | Parts in an EV run for different hours (a BMS part also works while charging; a gate driver only while driving); the vehicle mission stays one system setting because the target is for the vehicle (team decision 2026-12-04). | Team decision 2026-12-04 |

## 7. Equations

All equations are implemented once in `functions/` and cited by number in code comments.

**E1 · Kelvin.** T[K] = T[°C] + 273.15

**E2 · Arrhenius acceleration factor** from the part's test temperature T_s to a use temperature T:

  AF(T) = exp[ (Ea / k) · (1/T − 1/T_s) ],  with k = 8.617333×10⁻⁵ eV/K

AF > 1 when T < T_s, and AF = 1 when T = T_s. Example: Ea = 0.7, T = 55 °C, T_s = 125 °C gives
AF = 77.65.

**E3 · Equivalent device-hours at the use condition.**  D = Σ_g n_g · T_g · AF_eff,g over the part's
test groups g (one group for most reports), with r = Σ_g r_g failures (AF_eff from E6; for one
temperature, AF_eff = AF(T_op)). Each group keeps its own test temperature.

**E4 · Failure rate: estimate and confidence bounds** (course exponential method, Recitation 12;
time-censored HTOL tests, r failures in D device-hours):

  λ̂ = r / D  (r ≥ 1);   λ̂ = −ln(0.5) / D = 0.693 / D  (r = 0, the 50% zero-failure estimate)
  upper p-percentile (p ≥ 0.5):  λ_p = χ²(p; 2r + 2) / (2D)    = k-factor × λ̂, k = χ²(p; 2(r+1))/(2r)
  lower p-percentile (p < 0.5):  λ_p = χ²(p; 2r) / (2D)        = 0 when r = 0
  95% CI = [λ_0.025, λ_0.975];  with r = 0 the upper bound is −ln(0.025)/D = 3.689/D (Table 3.7)

λ_0.60 is the bound suppliers publish (with r = 0, −ln(0.4)/D). Known answers (all in `tests/`):
Recitation 12 Examples 1, 2, 6, 7 (k-factors and CIs), Example 8 (zero failures: 433.2, 752.5,
1,872.3 FIT) and Table 3.7.

**E5 · FIT and MTTF.**  FIT = λ · 10⁹;  MTTF = 1/λ hours (∞ at a lower bound of 0).

**E6 · Dynamic AF over a temperature profile** {(T_i, w_i)}, Σw_i = 1. Average the **rates**:

  λ_profile = Σ w_i · λ(T_i)   ⇔   1/AF_eff = Σ w_i / AF(T_i)

This is equivalent to the Arrhenius average temperature T_aa of Tencer et al. (2004), defined by
exp(−Ea/kT_aa) = Σ w_i · exp(−Ea/kT_i). Never average the temperatures or the AFs. A band T_min–T_max
with time spread evenly is 1/AF_eff = (1/(T_max − T_min)) ∫ dT / AF(T), computed with 200 equal bins
(`operating_profile()`); e.g. 40–105 °C from a 125 °C test gives AF_eff = 11.9 (AF(105 °C) = 2.9,
AF(40 °C) = 254).

**E7 · Component life functions** (A1), with t in operating hours:

  R(t) = e^(−λt),  F(t) = 1 − R(t),  f(t) = λe^(−λt),  h(t) = λ

**E8 · Series system** over the selected slots S (1 ≤ |S| ≤ 6):

  R_sys(t) = Π_{j∈S} R_j(t) = exp(−λ_sys · t),  λ_sys = Σ_{j∈S} λ_j

Also: FIT_sys = λ_sys · 10⁹ and MTTF_sys = 1/λ_sys. The baseline sums estimates; the bound scenarios
sum every part's 2.5th or 97.5th percentile.

**E9 · B0.1 life.**  B0.1 = −ln(1 − 0.001) / λ_sys = 0.0010005 / λ_sys

**E10 · Warranty ratio.**  WR = B0.1 / t_w (WR ≥ 1: B0.1 outlasts the warranty).

**E11–E14, E16** (paired Monte Carlo differences, P(B outlasts A), P(meets warranty), P(best)):
**retired in v4** with the Monte Carlo draws. Their numbers are kept for reference.

**E12 · Warranty exposure: expected warranty failures and cost** for a fleet of N vehicles over the
warranty t_w, at the baseline and at each bound:

  E[failures of part i] = N · (1 − e^(−λᵢ·t_w))
  Warranty cost = Σᵢ E[failures of part i] · C_fail,i
  Total cost = N · Σᵢ (unit price)ᵢ + Warranty cost

C_fail,i is the cost of replacing the failed part: its unit price unless a replacement cost is given (A14). The system's failures,
N · (1 − e^(−λ_sys·t_w)), equal the sum of the parts' expected failures to first order when F is small.

**E15 · Test evidence from a report summary (A11).** A published FIT (or 1/MTTF) λ_pub at
reference temperature T_ref, confidence CL and f failures implies

  n · t = χ²(CL; 2f + 2) / (2 · λ_pub · AF(T_ref))

with AF from the supplier's Ea (E2). Known answer: 6.211 FIT at 55 °C, 60%, f = 0 from a 125 °C
test gives n·t = 1.9×10⁶ device-hours, TI C2000's raw data.

**E17 · Reliability requirement.** For mission time t_m and target R*: the 95% lower confidence bound
R_L = exp(−λ_0.95 · t_m) with the one-sided 95% upper bound λ_0.95 (E4, E18); "meets the target" ⇔
R_L ≥ R* (A13). For a system, λ_0.95 is the sum of the parts' bounds (conservative). Known answer at
T_op = T_test with r = 0: R_L = exp(−t_m · (−ln 0.05)/D).

**E18 · Maximum failure rate (course chi-square k-factor method).** One-sided (1 − α) upper bound on an
exponential rate from r failures in D device-hours at the use condition: r = 0 → λ₁₋α = −ln(α)/D;
r ≥ 1 → λ̂ · k with λ̂ = r/D and k = χ²(1 − α; 2(r + 1))/(2r). Both equal χ²(1 − α; 2r + 2)/(2D) (E4).

**E19 · Target test.** H₀: λ ≥ λ* (target not met), λ* = −ln(R*)/t_m. Exact p-value = P(X ≤ r) with
X ~ Poisson(λ* D). Reject at α ⇔ λ₁₋α < λ*. Minimum MTTF = 1/λ₁₋α; minimum R(t_m) = exp(−λ₁₋α t_m).

**E20 · Maximum demonstrated temperature.** The use temperature at which E18 equals λ*:
AF_needed = χ²(1 − α; 2r + 2)/(2 n T λ*), then 1/T = 1/T_test + k ln(AF_needed)/Ea (inverse of E2).

**E21 · Two-rate test.** Exact conditional test that two Poisson rates are equal: given f₁ + f₂
failures, f₂ ~ Binomial(f₁ + f₂, D₂/(D₁ + D₂)) under H₀. With f₁ = f₂ = 0, p = 1 (no evidence).

**E22 · Saving from a change.** For a "before" and an "after" combination: saving = cost_before −
cost_after for purchase, warranty and total cost (E12), at the baseline and at each bound.

**E23 · Break-even replacement cost.** C* = (purchase_after − purchase_before) / (failures_before −
failures_after). Implemented and tested (`break_even_replacement_cost()`), not reported: the
recommended parts are cheaper to buy (Section 10).

**E24 · Expected test failures to match** (life models, internal, A16). Every model must reproduce the
same test evidence as the exponential: μ = λ · D, with λ the E4 estimate or percentile (μ = 0.693 for the
zero-failure estimate, 3.689 for its 97.5th percentile, r with r failures, 0 for a zero lower bound).

**E25 · Scale fitted to the test.** Each test group g has n_g devices run t_g = T_g · AF_g equivalent use-hours;
expected failures are the summed cumulative hazards, Σ_g n_g H(t_g) = μ:
Weibull H(t) = (t/η)^β, so η^β = Σ_g n_g t_g^β / μ (Weibayes); lognormal H(t) = −ln(1 − Φ(ln(t/t50)/σ)), t50
solved numerically; exponential (β = 1) λ = μ / D, exactly E4. A report summary (FIT/MTTF) gives n·T only, so
T = 1,000 h (AEC-Q100 HTOL) is assumed for it.

**E26 · Average failure rate over the mission** (Lesson 12): AFR = H(mission)/mission, so R(mission) =
e^(−AFR·mission) is exact and a series system adds AFRs. For the exponential AFR = λ (the FIT).

**E27 · Planning: sample size or test time** (Recitation 12). Device-hours to demonstrate λ_obj with
confidence c and at most r failures: n·T = χ²(c; 2r + 2)/(2 λ_obj) (r = 0: −ln(1 − c)/λ_obj); solve for
n or T. Known answers: Examples 9, 10, 12, 13 (928 units, 3,392 h, 12 units, 16,094 h).

**E28 · Power of the two-rate test.** For expected failures μ₁ and μ₂ (μ = λ·D), power = Σ over the
Poisson outcomes of P(f₁, f₂) · 1[the E21 one-sided p ≤ α], computed exactly.

**E29 · Failures needed for a comparison.** The smallest μ₁ (better supplier's expected failures,
equal device-hours) at which E28 reaches 80% for a true rate ratio ρ; device-hours = μ₁/λ.

**E30 · Chance of a recall** (A18). Field failures of part type s in a fleet of N vehicles over the warranty are
Poisson with mean μ_s = N (1 − e^(−q_s λ_s t_w)); P(recall of s) = P(X ≥ k) = 1 − Σ_{j<k} e^(−μ_s) μ_s^j / j!.
P(at least one recall) = 1 − Π_s (1 − P_s) (independent part types, A4).

**E31 · Expected recall cost** (A19): Σ_s P_s × N × C_recall. Cost of poor quality COPQ = warranty replacements
(E12) + expected recall cost; total = purchase + COPQ. Every term at the estimate and at the 2.5th / 97.5th
percentile failure rates.

**E32 · Hypothetical supplier population** (A21). Per slot, ln FIT_true ~ Normal(ln FIT_TI, s), s = ln(10)/1.96,
where FIT_TI is the slot's TI estimate at 55 °C (E4).

**E33 · Hypothetical test result** (A1, A22). r ~ Poisson(λ_true · n · t · AF(T_test → 55 °C)), λ_true = FIT_true × 10⁻⁹;
the simulator then sees only (T_test, t, n, r), never λ_true. The truth is stored at 55 °C (`fit_true_55c`) and
moved to any condition with the simulator's own AF: λ_true(cond) = λ_true(55 °C) · AF(55 °C → T_ref) / AF_eff(cond → T_ref).

**E34 · Slot tiers (step 7).** For candidates i, j of one slot, the exact two-rate test (E21) on per-vehicle rates
(failures f, device-hours D/q at the user's condition): i is significantly more reliable than j if the one-sided
p < 0.05. Tier 1 = candidates no other candidate is significantly more reliable than; remove them and repeat.
One tier = tied: the tests cannot separate them. Zero failures everywhere gives one tier.

**E35 · Combination comparison (step 7).** Combination a is significantly more reliable than b only if in every slot
where they differ a's part is not significantly less reliable, and in at least one it is significantly more
reliable. A combination of tier-1 parts is never beaten, so the recommended combination (A23) is never
significantly less reliable than any other.

**E36 · Operating temperature per part (A26).** AF_i = AF(T_op,i ← T_test,i) (E2), with T_op,i the part's own
operating temperature if given, else the system condition; then E3–E5 as before.

**E37 · System with series and parallel slots (A27).** Each slot s has its block reliability
R_s(t) = exp(−q_s λ_s t) (its q parts all needed, A10). Series slots S and the parallel branch P:

  R_sys(t) = Π_{s∈S} R_s(t) × [ 1 − Π_{p∈P} (1 − R_p(t)) ]

With no parallel slots this is exp(−Σ q λ t), E8. Known answer: two blocks of 10⁻⁶ /h in parallel over
1,000 h: R = 1 − (1 − e^−0.001)² = 0.999999001; series 0.9999 with parallel 0.999 and 0.998:
0.9999 × (1 − 0.001 × 0.002) = 0.999898.

**E38 · Equivalent system FIT, bounds and B0.1 (A27).** A system with a parallel branch has no constant rate,
so every system "FIT" is the equivalent rate over the mission, FIT_eq = −ln R_sys(t_m) / t_m × 10⁹ (equal to
Σ q·FIT when all slots are in series). R_sys increases with every part's R, so putting each part's 95%
maximum rate (E18) into E37 gives the system's 95% lower bound (A13); the target is met if it is ≥ R*. System
warranty failures (vehicles whose system fails) are N (1 − R_sys(t_w)); the parts' warranty replacements
and costs are E12, unchanged. B0.1 solves R_sys(t) = 0.999 (E9 when all slots are in series).

**E39 · Hours powered per part (A29).** A part powered t_i hours of the vehicle's mission T has the rate
λ_i per powered hour (E4; its FIT and MTTF) and acts at the vehicle level with λ_i · t_i / T. Every
vehicle-level quantity uses that rate: FIT per vehicle q_i λ_i t_i / T, R(mission) = exp(−q_i λ_i t_i), the
target check (A13), warranty failures N q_i (1 − e^(−λ_i t_i t_w / T)), recall risk (E30) and the system
(E37–E38). With t_i = T every number is unchanged. Life models (A16) average the hazard over t_i.

## 8. Calculation engine

v4 has **no random draws in the simulator**: every output is a closed-form estimate and its 95%
bounds (E4), so results are exact and reproducible. One **baseline setting** is used throughout
(55 °C, 2,920 h, Ea 0.7 eV, exponential life, the failure-rate estimate); every change is one row of a
single sensitivity table (Section 9, Table 5), as the professor asked.

**8a. Per candidate:** AF_eff (E2, E6) → D = n·T·AF (E3) → λ̂, λ_0.025, λ_0.975 and λ_0.95 (E4,
E18) → FIT, MTTF, R(mission), B0.1, warranty failures and costs at the estimate and at each bound
(E5, E7, E9, E12); R, MTTF and B0.1 take their lower bound from the rate's upper bound.

**8b. Per combination:** the same outputs for λ_sys (E8), the requirement with the summed 95% bounds
(E17), ranking by estimated FIT, and the lowest-cost combination.

**8c. Simulation is kept only where it answers a question about the method itself:** the
known-truth coverage study (11e, Poisson-sampled test outcomes) and nothing else. Power (E28) is
computed exactly, not simulated.

## 9. Preliminary Results

> Superseded (team decision 2026-11-16): these results belong to the Preliminary Results report. The second
> report (rough draft) will be redone with the current simulator; its notes are in `docs/report_draft_notes.md`.


**Kept apart from the simulator code** (team decision 2026-11-01): `analysis/01_preliminary_results.py`
only *calls* the simulator and writes to `reports/preliminary_results/` (`tables/`, `figures/`,
`key_numbers.md`). It runs our library parts through the user-facing simulator as if they were a
vehicle maker's candidates (one part per qualification family, A9), priced as in A15
(`analysis/common.py` holds the shared settings).

**Baseline** (team decision 2026-11-01, method v4 2026-11-14): 55 °C (the parameter table's
reference temperature), mission 2,920 h (A7), target R ≥ 0.999 with 95% confidence (A13), Ea 0.7 eV,
exponential life, the failure-rate estimate. Figures are drawn with plotnine in `analysis/plots.py`.

| # | Analysis | Statistic | Output |
|---|---|---|---|
| 0 | How the simulator is used | flowchart (TA feedback) | Figure 0 |
| 1 | Calculated parameters for every part in the parameter table | AF, D, FIT estimate and 95% CI, MTTF, 60% FIT next to the published FIT/MTBF/AF; which value is used | Table 0 |
| 2 | Common basis: every candidate at 55 °C | E2–E9, E17, E18 | Table 1, Figure 1 |
| 3 | Supplier comparison within each slot | estimates with 95% CIs side by side; exact test in 9b | Table 2 |
| 4 | System: all 16 combinations | system FIT (estimate, bound scenarios), R, lower bound, meets target | Table 3 |
| 5 | Life distributions | F(mission) per 1,000 vehicles under the exponential, lognormal (σ 0.5, 1.5) and Weibull (β 2.4, 0.8) | Table 4 |
| 6 | Sensitivity, one setting at a time | failures per 1,000 (most / least reliable), target met, warranty and total saving | Table 5 |
| 7 | Temperature sweep 25–150 °C; profile vs its mean | failures per 1,000 (estimate and bound band) | Figure 2, `profile_vs_mean_temperature.csv` |

**Results (2026-11-14):**
- **Calculated parameters (Table 0):** 17 of 19 parts calculated from their own test data. 8 differ
  from the published FIT (RH850 family, LTC6811-1, ADuM141E, ADuM4135) and the calculated value is
  used; the ADI parts' AF was blank in the table and is calculated (77.65). ISL78714 and MAX31730
  cannot be calculated (blank raw value) and stay excluded.
- **Per part at 55 °C (Table 1):** FIT estimates 0.088 (BQ79656, TMP4719) to 11.6 (RH850); C2000
  4.70 (95% CI 0–25.0). Every part meets the target (95% max FIT 0.38–50 vs 343 allowed).
- **Per slot (Table 2):** the TI candidate has the lower estimate in every contested slot, but every
  pair of 95% intervals overlaps (and the exact tests in 9b are not significant).
- **System (Table 3):** all-TI is the most reliable: FIT 6.36 (every part at its bound: 0–33.8),
  95% lower bound on R(2,920 h) 0.99992, meets the target, 0.019 failures per 1,000 vehicles
  (0–0.099). The least reliable (RH850 + LTC6811 + ADuM141E + ADuM4135 + TMP4719 + TMCS1101) has FIT
  13.7 (0.006–72.9) and also meets the target at 55 °C.
- **Temperature (Figure 2):** most reliable system demonstrated up to 90 °C, least reliable up to
  80 °C (5 °C grid; exact values in 9b). On the 40/70/105 °C profile the system FIT is 3.77× its
  value at the 62 °C mean.
- **Life distributions (Table 4):** with the wear-out shapes (σ 0.5, β 2.4) the mission failures fall
  to ~0 because the 2,920 h mission is far shorter than the equivalent test time (78,000 h per
  device at 55 °C), and the ranking flips (the RH850's 150 °C test gives it the longest equivalent
  time). The defect shapes give 0.000015 (lognormal σ 1.5) to 0.036 (Weibull β 0.8) per 1,000 for the
  all-TI system. The exponential is therefore the conservative choice, as SEMATECH (2000, p. 29)
  notes for few or zero failures.
- **Sensitivity (Table 5):** the failure-rate bounds (0 to 0.099 per 1,000, all-TI) and Ea (0.005 at
  0.9 eV to 0.064 at 0.5 eV) move results most; the hot profile is the one setting where the least
  reliable system stops meeting the target. The total saving of the change stays $3,080–3,083 in
  every row.
- **Data caveat (team decision 2026-11-02):** every result is *demonstrated reliability from the
  qualification test data in our table*. RH850 is very likely under-rated; LTC6811-1, ADuM141E and
  ADuM4135 may be optimistic (Section 14). The same caveat heads every key-numbers file
  (`analysis/caveats.py`).

### 9b. Significance and confidence

`analysis/02_significance.py` (statistics in `functions/significance.py` and `functions/planning.py`,
tests in `tests/test_significance.py` and `tests/test_planning.py`) writes `sig_*` tables and
figures and `key_numbers_significance.md`. Course methods only: chi-square bounds, exact Poisson
tests, one-sample t-test and exact proportion CIs.

| # | Test | Result (2026-11-14) |
|---|---|---|
| 1a | Calculated vs published TI FIT, one-sample t-test on log10(calculated / published), 6 families | mean ratio 0.92 (95% CI 0.71–1.20), t = −0.80, p = 0.46: not significantly different |
| 1b | Coverage of the 95% interval, 1,000 known-truth suppliers, exact CIs | central 98.7% (97.8–99.3%), upper bound 99.7%: valid (conservative) in every evidence group |
| 2a | Per part, 95% maximum failure rate and target test (E18, E19); max demonstrated temperature (E20) | all 10 parts demonstrate the target (largest p = 1.2×10⁻⁹); RH850 83 °C, C2000 97 °C, TMCS1101 121 °C, ADuM4135 152 °C, ADuM141E and LTC6811 155 °C, ISO7741 and UCC21750 176 °C, TMP4719 and BQ79656 179 °C |
| 2b | System: sum of 95% bounds vs target; max demonstrated temperature (bisection) | all-TI 27.5 FIT vs 343, demonstrated up to 92 °C; least reliable 59.3 FIT, up to 80 °C |
| 2c | Supplier differences per slot: exact two-rate test (E21) | p = 1.00, 1.00, 0.40, 1.00: no difference significant |
| 2d | 40/70/105 °C profile vs its 62 °C mean | 3.77× at Ea 0.7 eV (2.03× at 0.5 eV, 7.59× at 0.9 eV) |

### 9c. How much data is enough? (TA feedback)

The TA suggested using the simulator to find how much data supplier comparisons need. Course method:
Recitation 12 planning (E27) and the power of the exact test (E28–E29).

| # | Question | Result (2026-11-14) |
|---|---|---|
| 3a | Devices needed (zero failures, 1,000 h) to demonstrate R(2,920 h) ≥ 0.999 at 55 °C | 113 per part tested at 125 °C, 34 at 150 °C; our tests had 231–101,758, so **demonstrating the target needs far less data than we have** |
| 3b | Expected failures in the better supplier's test for 80% power | 65 at a 1.5× true difference, 20 at 2×, 6.7 at 3×, 2.5 at 5×, 0.9 at 10×; at C2000's rate a 2× difference needs 29× the C2000 test's device-hours |
| 3c | Power of our own comparisons | 1% if the alternative were truly 2× worse, 9–13% at 5×, 35–55% at 10× |

**Reading:** the data are sufficient to show every part meets the target (the professor's point) but
not to rank suppliers: zero-failure tests can only separate suppliers whose rates differ by about
10× or more, and a 2× difference needs about 20 failures in each test.

### 9d. Rough draft results (report 2, method v4)

`analysis/rough_draft/01_results.py` → `reports/rough_draft/results/` (tables r1–r8, figures 1–3,
`key_numbers.md`). Case study: the ten usable library parts (one per family), all six slots, A17 quantities,
Sheet2 prices; baseline 55 °C, 2,920 h, Ea 0.7 eV, exponential, the estimate. R1 parts on one basis; R2 our
60% bound vs published FITs; R3 known-truth coverage; R4 the three picks and the least reliable combination;
R5 temperature sweep; R6 the sensitivity table (one change per row: rate percentiles, Ea 0.5 / 0.9 / range,
mission ½ / ×2 / TI's 15,768 h, 40–105 °C band, target 0.9999, quantities 1, four life models); R7 what the
tests can demonstrate (ppm); R8 the life models tried. Notes for the report: `docs/report_draft_notes.md`.

**First results (2026-11-17):** most reliable = safest = all-TI combination, system FIT 10.1 (0–53.5), 95%
maximum 43.5 ≤ 343, so it meets the target; cheapest meeting the target swaps in the LTC6811-1; least reliable
(RH850 + ADI parts) 19.7 FIT, 1.95×. All 16 combinations meet 0.999 at 55 °C; the target holds up to 80 °C
(after) and 70 °C (before). The most reliable pick is unchanged in every exponential sensitivity row; the
lognormal and Weibull β 2.4 move only the MCU pick to the RH850 (its 150 °C test is longest in equivalent
time). Coverage of the course interval 98.4%.

## 10. Warranty exposure, cost and Financial Impacts

### 10b. Rough draft financial impacts (report 2)

`analysis/rough_draft/02_financial_impacts.py` → `reports/rough_draft/financial/`. Before = least reliable
combination (a choice without the simulator), after = the simulator's most reliable pick, per 100,000 vehicles
over 2,920 h: purchase, warranty replacements (E12) and expected recall cost (E30–E31, A18–A19). First results
(55 °C, k = 10, $440): after is $1.25 M cheaper to buy; COPQ before $114,578 → after $133 (97.5th percentile case:
$47.0 M → $12.5 M); over a 40–105 °C band the COPQ saving is $26.5 M (estimate). The most reliable pick costs
$0.5 M more to buy than the cheapest combination meeting the target, which its avoided COPQ repays only at
the 97.5th percentile with a recall cost above $4,633 per vehicle.

**How warranty exposure is calculated** (E12, A14):
1. Each part's failure rate λᵢ at the user's condition comes from the simulator (E4): the estimate
   for the baseline, then its 2.5th and 97.5th percentiles.
2. Expected warranty failures of part i over the warranty t_w for N vehicles: N · (1 − e^(−λᵢ·t_w)).
   Each failure is a replacement of the failed component.
3. Warranty cost = Σᵢ expected replacements of part i × cost of one replacement, which is the part's
   unit price unless a replacement cost is given.
4. Total cost = purchase (N × Σ unit prices) + warranty cost.

**Cost model, built into the simulator** (A14, E12):
- **Defaults:** N = 1,000 vehicles; t_w = the mission hours; C_fail = the part's unit price (the
  failed component is replaced; labour and logistics are not included).
- **Prices:** Sheet2 of `parameter_table.xlsx` (distributor prices with links), cleaned into
  `data/prices.csv`: the candidate's own price if entered, else the Sheet2 average for its slot (A14).

**Financial Impacts analysis** (team decisions 2026-11-02; `analysis/03_financial_impacts.py`,
statistics in `functions/finance.py`, tests in `tests/test_finance.py`, outputs in
`reports/financial_impacts/`). Report writing happens outside the repo.
- **Change evaluated:** BEFORE = the least reliable combination of our library candidates
  (RH850 + LTC6811-1 + ADuM141E + TMP4719 + ADuM4135 + TMCS1101); AFTER = the simulator's
  recommended, most reliable combination (all TI).
- **Cost:** per 1,000 vehicles; purchase at Sheet2 prices (A15); warranty = expected replacements over
  2,920 h × the component's unit price (team decision); total = purchase + warranty.
- **Conditions:** 55 °C and the 40/70/105 °C profile (the hot case).
- **Uncertainty (professor's feedback):** baseline at the failure-rate estimates, rerun with every part
  at its 2.5th and at its 97.5th percentile. No figure (none required).
- **Engineering evaluation time:** dropped (team decision 2026-11-02). It needs a measured
  reduction in evaluation time; the charter's 20% is a target, not a result, and no published study
  gives hours per supplier-reliability evaluation (searched: the only peer-reviewed figure, Robinson
  2010, JASIST 61(4), is 55.75% of engineers' time on all information work). $74.66/h is verified
  (NHTSA, Federal Register, 14 Feb 2025, docket NHTSA-2025-0004: BLS May 2023 engineer wage in motor
  vehicle manufacturing $52.56 ÷ 0.704) and kept for when a reduction can be measured.

**Results (2026-11-14, per 1,000 vehicles, 2,920 h):**

| Quantity | 55 °C: baseline (2.5th / 97.5th percentile) | 40/70/105 °C profile |
|---|---|---|
| Purchase saving | $3,080 (fixed prices) | $3,080 |
| Replacements, before → after | 0.040 → 0.019 (0 → 0; 0.213 → 0.099) | 0.252 → 0.117 (0 → 0; 1.344 → 0.624) |
| Warranty saving | $0.45 ($0.00; $2.40) | $2.85 ($0.00; $15.16) |
| Total saving | $3,080 ($3,080; $3,082) | $3,083 ($3,080; $3,095) |

- **Replacements** halve at every setting, but the absolute numbers are tiny, so the warranty saving is
  negligible next to purchase prices: almost all of the financial difference is the purchase price,
  which depends on the MCU family-proxy prices (A15).
- **Caveat:** the BEFORE combination is least reliable *by the evidence in our table*, which
  under-rates the RH850 and may over-rate the ADI parts (Section 9, Section 14).
- **Reading:** with Sheet2 prices the recommended suppliers are both more reliable and cheaper.

## 11. Evaluating the simulator

There are two questions here:
- **Verification:** did we code the equations correctly? (11a)
- **Validation:** do the results match reality? (11b, 11e)

### 11a. Verification tests (`tests/`)

Status: **all 127 pass** (`.venv/Scripts/python -m pytest`). Each statistic has a known answer and a
degenerate case.

| Check | Expected | Test(s) |
|---|---|---|
| E2: AF(55 °C, test at 125 °C, 0.7 eV); T = T_test | 77.65 (the table's 77.6454); AF = 1 | `test_equations::test_af_*` |
| E4 known answer: TI C2000, n = 1900, T = 1000, 125 → 55 °C, 60%, r = 0 | 6.21 FIT (TI publishes 6.19) | `test_lambda_known_answer_ti_c2000`, `test_upper_percentile_equals_supplier_bound` |
| E4: Recitation 12 Examples 1, 2, 6, 7, 8 and Table 3.7 | k = 0.6108/1.5444, 1.4531, 0.6953/1.3966; 41.2–584.5 FIT; 433.2, 752.5, 1,872.3 FIT; k0 table | `test_k_factors_*`, `test_ci_recitation_example_7`, `test_zero_failures_recitation_example_8`, `test_zero_failure_factors_table_3_7` |
| E4 degenerate: r = 0 lower bound; 10× the evidence | 0; every value 10× lower | `test_zero_failure_lower_bound_is_zero`, `test_estimate_and_bounds_ordered_and_scale_with_evidence` |
| E6 | one-bin profile = single temperature; 12.3 vs 46.3; = Tencer T_aa | `test_effective_af_*` |
| E7–E10 | R(MTTF) = e⁻¹; system FIT = sum; R_sys(B0.1) = 0.999; WR = 1 at B0.1 | `test_reliability::*` |
| select() | known answer at T_op = T_test; bounds flip for R/MTTF/B0.1; system = sum of parts in every case; target ⇔ E19 | `test_candidates::*` |
| E12, E22–E23 | costs per case; saving known answer; break-even known and degenerate | `test_finance::*` |
| E24–E26 | course formula for the exponential; Weibull β = 1 = exponential; every model passes through the test point | `test_life_models::*` |
| E27–E29 | Recitation 12 Examples 9, 10, 12, 13; power = direct enumeration; equal rates ≤ α | `test_planning::*` |
| 11b, 11e | TI reproduced, AF matches the table, mismatches flagged; coverage ≥ 94% / 97% | `test_validation::*` |

### 11b. Real result 1: the parameter table's published FIT, MTBF and AF ✅

- **Team decision (2026-10-31):** the published values are used to **validate** the calculation.
  They are **not model inputs**, so the check is independent.
- **Method** (`validation.supplier_check()`, Table 0, 9b test 1a): for every usable part, calculate
  the supplier convention (the chi-square 60% bound at the published reference temperature, Ea 0.7 eV)
  and compare it with the published FIT; MTBF = 1e9 / calculated FIT; AF at 0.7 eV against the table.
- **Result:**

| Family | Published FIT | Calculated at 60% | Ratio | Verdict |
|---|---|---|---|---|
| TI C2000 | 6.19 | 6.21 | 1.00 | reproduced |
| TI TMCS1101 | 1.7 | 1.69 | 1.00 | reproduced |
| TI BQ79656, TMP4719 | 0.1 | 0.116 | 1.16 | reproduced (TI rounds to 0.1) |
| TI ISO7741, UCC21750 | 0.2 | 0.135 | 0.68 | reproduced within 2× (rounded) |
| Renesas RH850 | 0.0011 | 15.3 | 13,900 | calculated higher: Renesas uses more data (verified) |
| ADI LTC6811-1 | 33.95 | 0.32 | 0.009 | calculated lower: ADI's basis differs (verified) |
| ADI ADuM141E | 20.23 | 0.45 | 0.022 | calculated lower: basis unknown |
| ADI ADuM4135 | 11.28 | 0.37 | 0.033 | calculated lower: 11.28 not found in ADI's report |

  - **AF:** the calculated AF equals the table's AF wherever the table gives one (77.6454; 259.18 for
    the RH850); the ADI rows had no AF and use the calculated 77.65.
  - **MTBF:** matches TI's published MTBF; the table's MTBF and FIT disagree with each other for
    BQ79656/TMP4719 (rounding) and LTC6811-1 (MTBF 6.07×10⁹ h ⇔ 0.16 FIT, not 33.95).
  - **Conclusion:** every published value that rests on the same test data as our table is reproduced;
    the ones that are not rest on different data (Section 14). The calculated values are used.

### 11c–11d. Handbooks and field evidence `[DROPPED]`

Dropped by team decision (2026-10-31): the team will not supply handbook or field data, and public
per-part handbook figures are incomplete (TI's C2000 FMEDA rates are under NDA). A8 (only thermal
mechanisms) means the simulator is expected to under-predict field failure rates; this is stated as
a limitation.

### 11e. Known-truth coverage study ✅

1. Invent 1,000 synthetic "suppliers", each with a true FIT (log-uniform 0.01–100 FIT at 55 °C).
2. Generate an HTOL result for each by Poisson-sampling failures from realistic n (231–101,758),
   T = 1,000 h and T_test 125 or 150 °C (Ea 0.7 eV in truth and estimate).
3. Compute the 95% interval exactly as `select()` does (E4).
4. Count how often it contains the truth.

**Result (seed 11):** central interval 98.7% overall (99.7%, 99.6%, 99.2%, 95.9% by expected failures
< 0.1, 0.1–1, 1–10, > 10); upper bound 99.7%. The chi-square interval is valid and conservative
everywhere. **Why the zero-failure lower bound must be 0:** reading the zero-failure formula at the
2.5th percentile instead (−ln(0.975)/D, positive) gave only **81%** coverage in this study (2,000
suppliers), because a very reliable part with zero failures can have a true rate below any positive
bound.

### 11f. Grading the simulator's claims against a known truth (C6, C8) ✅

`pick_study()` in `functions/validation.py`: 200 independent draws of the hypothetical suppliers (3 per slot,
Section 4b, seeds 5300–5499), each run through `select()` at 55 °C, 2,920 h. The truth is never shown to the
simulator; it grades what the simulator says. Repeated with every test's sample size × 10 … × 10,000 to show
what more evidence does.

| Test size | Target verdict correct | False pass | 95% interval covers truth | Claims per slot | Claims correct | Lowest estimate truly best | Runs with a recommendation | Recommended truly meets | Median (95th pct) extra failures per 1,000 vehicles vs truly best |
|---|---|---|---|---|---|---|---|---|---|
| ×1 (realistic) | 99.8% | 0% | 99.4% | 0.09 | 99.1% | 38.6% | 91.5% | 100% | 0.015 (0.070) |
| ×10 | 100% | 0% | 98.5% | 0.39 | 99.6% | 49.3% | 100% | 100% | 0.008 (0.035) |
| ×100 | 100% | 0% | 97.5% | 1.06 | 99.9% | 67.7% | 100% | 100% | 0.002 (0.010) |
| ×1,000 | 100% | 0% | 96.4% | 2.11 | 100% | 92.5% | 100% | 100% | 0.0003 (0.001) |
| ×10,000 | 100% | 0% | 95.6% | 2.86 | 100% | 99.0% | 100% | 100% | 0.0000 (0.0001) |

**Reading it:**
- **The claims are right.** No part that truly fails the target was ever passed; 99%+ of "significantly more
  reliable" claims are true; the 95% interval covers the truth at least 95.6% of the time. Every recommended
  combination truly meets the target.
- **The lowest estimate is not the truly best part** at realistic test sizes (39%; a random guess among 3 is
  33%), because zero-failure tests rank by test size. With 10,000× more testing it is 99%: the method finds the
  best part once the tests contain the information.
- **The recommendation is close to the truly best combination at the vehicle level:** a median of 0.015 extra
  failures per 1,000 vehicles over 2,920 h (95th percentile 0.07).
- In 8.5% of realistic runs no combination of the 3 hypothetical suppliers per slot was shown to meet the
  target, though one truly did: the simulator was cautious (too little test data), never wrong.

## 12. Code architecture

```
functions/                 the simulator (plain functions, all tested)
  arrhenius.py      kelvin(), accel_factor(), effective_af()                          E1, E2, E6, A2
  evidence.py       device_hours(), lambda_hat(), lambda_percentile(), lambda_ci(),
                    lambda_bound(), k_factor(), fit(), mttf_hours()                    E3–E5, A5
  reliability.py    reliability(), unreliability(), density(), hazard(), series_lambda(),
                    b_life(), warranty_ratio(), DEFAULT_WARRANTY_HOURS                 E7–E10, A7
  candidates.py     select(candidates, profile, mission_hours, ...)  THE SIMULATOR   E12, E15, E17, A11–A14
                    price_for(), load_prices(), library_candidate()
  system.py         system_reliability(), equivalent_rate(), system_b_life()   E37–E38, A27
  scenarios.py      part_preview(), system_scenarios(), reliability_curve()    the dashboard's calls
  interface.py      parse_profile(), read_candidates(), summary_text(), key_table(), detail tables
  library.py        load_library(), get_part()                                        component library
  life_models.py    mission_afr(), lognormal_t50(), lognormal_cum_hazard()  (internal) E24–E26, A16
  planning.py       unit_hours_needed(), sample_size(), required_test_time(),
                    two_rate_power(), failures_for_power()                            E27–E29
  significance.py   max_failure_rate(), target_test(), max_demonstrated_temp(), two_rate_test(),
                    one_sample_t(), proportion_ci()                                   E18–E21, 9b
  validation.py     supplier_check(), coverage_study()                                11b, 11e
  finance.py        combination_costs(), compare_costs(), break_even_replacement_cost()  E12, E22–E23
code/
  01_clean_data.py       raw xlsx → data/components.csv, data/prices.csv, data/reference/published_fit.csv
  03_compare_life_models.py  INTERNAL: the same inputs under the exponential, lognormal and Weibull
  02_run_simulator.py    the program users run: asks for temperature, mission hours and candidates
                         (or --temp --hours --candidates file.csv); prints SUMMARY → key table →
                         details; saves CSVs to results/tables/runs/ (git-ignored)
analysis/                  report analyses, kept apart from the simulator (they only call functions/)
  common.py                   shared baseline, candidates and prices
  01_preliminary_results.py   Section 9 → reports/preliminary_results/
  02_significance.py          Sections 9b, 9c → reports/preliminary_results/ (sig_*)
  03_financial_impacts.py     Section 10 → reports/financial_impacts/  (the three above are frozen at v3)
  rough_draft/case_study.py   rough-draft inputs (A17–A19)
  rough_draft/01_results.py   Section 9d → reports/rough_draft/results/
  rough_draft/02_financial_impacts.py  Section 10b → reports/rough_draft/financial/
  plots.py                    every report figure (and the flowchart), drawn with plotnine
reports/preliminary_results/  tables/, figures/, key_numbers.md, key_numbers_significance.md
reports/financial_impacts/    tables/, key_numbers_financial.md
reports/rough_draft/          results/ and financial/: tables/, figures/, key numbers (report 2)
data/
  components.csv, prices.csv, codebook.md, examples/candidates_example.csv, reference/, raw/
tests/
  test_library, test_equations (E1–E6), test_reliability (E7–E10), test_candidates (the simulator),
  test_interface, test_validation (11b, 11e), test_significance (E18–E21), test_life_models
  (E24–E26), test_planning (E27–E29), test_finance (E22–E23), test_analysis
```

- A candidate is a plain dict (or a row of a candidates CSV): slot, name, test temperature, and
  either test hours + sample size + failures or a FIT / MTTF (see `data/codebook.md`).
- A profile is one temperature or a list of (temperature °C, fraction), e.g. `[(40, 0.5), (70, 0.5)]`.
- `select()` returns tables and does no plotting or printing; a later web front end would call it
  directly.

## 13. Build order

Each milestone ended with its tests passing and this file updated.

| # | Milestone | Status |
|---|---|---|
| M1 | Component library from `parameter_table.xlsx` | ✅ 19 parts, 17 usable |
| M2–M6 | Equations, Monte Carlo engine, verification and validation (v1–v3) | ✅ superseded by M8 (tag `v1-gamma-model`) |
| M6b–c | The user-facing simulator: `select()`, `code/02_run_simulator.py`, Sheet2 costs | ✅ |
| M7a–c | Preliminary Results, significance, Financial Impacts (v3) | ✅ |
| M8 | Method v4 after the instructors' feedback: course exponential estimate and CIs, calculated parameter table, lognormal/Weibull, single sensitivity table, cost reruns at the 2.5th/97.5th percentiles, data thresholds, flowchart | ✅ 2026-11-14 |
| — | Report writing (.docx) | done by the team outside the repo |
| — | Web front end over `select()`; quantity per slot | `[LATER]` |

## 14. Data issues

**Rule:**
- The simulator uses only the parts' **raw test data**, which keeps the common basis.
- Published FITs are stored in `data/reference/` and are never model inputs; they are used only
  to validate the simulator (11b).
- Only the TI rows are model data (A20); the other suppliers' rows are reference only.
- A part missing any of T_test, t, n, f or Ea is `usable = False` and is excluded from simulation.
  We never fill the gap with a guess.
- The raw table's "Mission time = 120,000 hours" column isn't used.

**Missing values** (parts excluded until the values are found in the supplier reports):
- **Renesas ISL78714:** failures blank. Its published 3.72 FIT is verified and comes from seven HTOL
  test groups, so we need each group's temperature, duration, sample size and failures.
- **ADI MAX31730:** sample size blank.

**Validation mismatches explained (2026-12-02):**
- **Renesas RH850:** our test data matches the Renesas AEC-Q100 report (HTOL 150 °C, 1,000 h, 3 × 77 = 231
  devices, 0 failures, p. 3). The published 0.0011 FIT is Renesas's process-level "basic failure rate λb"
  (60%, 55 °C, Ea 0.7 eV, p. 7), not derived from that test, which supports about 15 FIT. Kept on test data.
- **ADI LTC6811-1, ADuM141E, ADuM4135:** back-calculating each published FIT (60%, 55 °C, Ea 0.7 eV) gives
  348 / 1,287 / 1,046 devices × 1,000 h, but the table lists 37,101 / 58,148 / 31,664 devices (30–107×). No
  Ea or confidence level explains it, and the LTC6811-1 row's own MTBF (6.07 × 10⁹ h = 0.165 FIT) contradicts
  its 33.95 FIT.
- **Decision (A20, 2026-12-03):** these 4 parts, plus ISL78714 and MAX31730 (blank values), are reference
  only. They are the evidence that suppliers report on different bases, which is the problem the
  simulator solves; they are not used as candidates in results.

**Other cleaning fixes:**
- "ASUM4135" corrected to ADuM4135.
- "Rensas" corrected to Renesas Electronics.
- Some prices are for orderable variants or family proxies; each is flagged in `flag`.
- Sheet2 lists no individual current-sensor prices, only a stated average (17.35 USD over 6
  products); the simulator uses that average (A14).

**Effect on results (team decision 2026-11-02: keep these parts, label the results).** RH850 is
likely under-rated (one 231-device test vs Renesas's larger verified basis); LTC6811-1, ADuM141E and
ADuM4135 may be over-rated (our FIT lower than ADI's). They stay in the library because removing them
would leave one candidate per slot and no comparison; every report states the caveat. Two fixes are
open: re-run with their published FITs as report-summary inputs (E15) as a sensitivity, or transcribe
the full test data from the Renesas and ADI reports.

**Calculated values are used** (team decision 2026-11-14). Wherever a parameter is missing (the ADI
rows' AF) or a published value does not match the test data (RH850, LTC6811-1, ADuM141E, ADuM4135),
it is calculated from the part's own test data and the calculated value is used: Table 0
(`reports/preliminary_results/tables/table0_calculated_parameters.csv`). Raw blanks that the
calculation itself needs (ISL78714 failures, MAX31730 sample size) cannot be calculated and stay
excluded.

**Published vs calculated FIT.** The team checked the supplier reports (2026-10-30). The raw table
**mixes FITs reported directly by manufacturers with FITs that can be calculated from the
transcribed test data**. A mismatch therefore usually means the manufacturer used a larger or
different dataset, not that a value is wrong.

These are stored, outside the model, in `data/reference/published_fit.csv`:
- `fit_published`, unchanged, with `fit_published_status`, `fit_published_source` and
  `fit_published_note` from `data/reference/fit_verification.csv`;
- `fit_calculated` and `fit_calc_ratio`, our chi-square bound at the same reference conditions.

The full table is in `data/codebook.md`. The headlines:

| Family | Published | Status | Calculated | Reading |
|---|---|---|---|---|
| TI (all) | 0.1–6.19 | not checked | ratio 0.68–1.16 | Reproduced within TI's rounding |
| Renesas RH850 | 0.0011 | verified (pp. 4, 7) | 15.3 | Renesas's basis is much larger than the 231-device HTOL test |
| ADI LTC6811-1 | 33.95 | verified (r582 p. 2) | 0.32 | Reported directly by ADI at 0.7 eV / 60%; our table's data isn't ADI's basis |
| Renesas ISL78714 | 3.72 | verified (7 HTOL groups) | — | Needs per-group data |
| ADI ADuM4135 | 11.28 | **not verified** | 0.37 | Left out of FIT comparisons until ADI replies |
| ADI ADuM141E | 20.23 | not checked | 0.45 | Check the report |

## 15. Changelog

| Date | Change |
|---|---|
| 2026-10-29 | v1: simulator design with Mode 1 Evaluate and Mode 2 Compare; equations, assumptions, build order. Saved in `docs/roadmap_history/ROADMAP_v1_simulator_2026-10-29.md`. |
| 2026-10-29 | v2: failure rates held as Gamma(f+1, D) distributions (the 60% bound kept as the datasheet-style value). Dynamic AF over temperature profiles built in. Ea uncertainty (A2). Nested Monte Carlo engine with common random numbers. New outputs P(WR ≥ 1) and P(B outlasts A) (E13–E14). Added Section 11, evaluating the simulator: verification, plus validation against supplier FITs, handbooks, field evidence and a known-truth coverage study. |
| 2026-10-29 | M1 done: `code/01_clean_data.py` builds `data/components.csv` (19 parts, 17 usable) with `data/codebook.md`; `functions/library.py` (`load_library`, `get_part`); 10 tests pass. Found that ISL78714's failure count is blank, so it's excluded alongside MAX31730. Added `pytest.ini`. |
| 2026-10-30 | Team verified published FITs against supplier reports (LTC6811, ISL78714 and RH850 verified; ADuM4135 not verified). Added `data/fit_verification.csv`, plus library columns `fit_published_status/source/note` and `fit_calculated`, `fit_calc_ratio`, `fit_calc_note`; published values are never overwritten. Added `functions/arrhenius.py` (E1–E2) and `functions/evidence.py` (E3–E5) with 9 tests in `tests/test_equations.py`; 23 tests pass. |
| 2026-10-30 | Team decision: keep published FITs **out of the model**. The model stays on test data only (the v2 approach). Published values, verification and our calculated FIT moved out of `components.csv` into `data/reference/published_fit.csv` and `data/reference/fit_verification.csv`, stored for a possible later decision. 11b put on hold. 25 tests pass. |
| 2026-10-31 | M2 done. `functions/arrhenius.py` adds `effective_af()` (E6, vectorized over Ea draws) and `draw_ea()` (A2). `functions/evidence.py` adds `draw_lambda()` (E4/A5, uniform or Jeffreys prior). New `functions/reliability.py` (E7–E10, E14). Tests: E6 one-bin degenerate, the 40/70/105 °C example (AF_eff 12.29 vs 46.30), the Tencer T_aa equivalence, the Gamma 60th percentile vs the chi-square bound (f = 0, 1, 3), 6.21 FIT from draws, series sum/product, R(B0.1) = 0.999, warranty ratio and P(WR ≥ 1). 50 tests pass. |
| 2026-10-31 | M3 done. New `functions/simulator.py`: `draw_library()` (8a, per-family draws for common random numbers, shared or independent Ea), `evaluate()` (Mode 1: component AF_eff, D, FIT, MTTF, R(t_w) and the 60% datasheet-style FIT; system FIT, MTTF, R(t_w), B0.1, WR, P(WR ≥ 1), all as median + 95% CI), `reliability_band()`, `qi()`, `failure_time_check()` (8c). A7 placeholder warranty 2,920 h (8 yr × 1 h/day, unsourced). 8c tolerance set to 5% from the MC error. All-TI at 55 °C: system FIT 7.0 (95% CI 1.1–40), B0.1 142,000 h, WR 49, P(WR ≥ 1) = 1.00; on the 40/70/105 °C profile: FIT 46 (8.7–186), WR 7.5 (1.8–39), P = 0.999. 68 tests pass. |
| 2026-10-31 | Team decision (A7): the 2,920 h warranty (8 yr × 1 powered-on h/day) is adopted as one warranty for the whole system, no longer a placeholder. Source for 1 h/day still to cite. |
| 2026-10-31 | M4 done. `functions/simulator.py` adds `compare()` (Mode 2: both configurations on one set of draws, E11 differences per draw for every system metric, P(meets warranty) for each), `p_outlasts()` (E13, ties count half) and `system_draws()` (shared by `evaluate()` and `compare()`). Tests: self-comparison gives Δ = 0 and P = 0.5; LTC6811-1 vs BQ79656 matches the closed form D_B/(D_A+D_B) = 0.733; paired per-draw differences; adding slots never lowers λ_sys. Example at 55 °C, A = all-TI: B = RH850 MCU gives system FIT 13.7 vs 7.0, P(B outlasts A) = 0.29; B = ADI AFE + isolator + gate driver gives 7.9 vs 7.0, P = 0.09. 73 tests pass. |
| 2026-10-31 | M5 done. 11a now maps every check to its test(s) and result. New checks: λ monotone in T_op over 25–125 °C; whole-pipeline check of `evaluate()` against numerical integration over the Ea density (median 4.47 vs 4.54 FIT, 97.5% 35.7 vs 34.0); MC precision over 10 seeds (median system FIT 7.03–7.37); Jeffreys prior lowers FIT. 77 tests pass. |
| 2026-10-31 | M6 done. Team decisions: (1) validate against the parameter table's published FIT, MTBF and AF (still never model inputs); (2) drop handbook (11c) and field (11d) comparisons. New `validation.supplier_check()` (11b) runs the full simulator at each part's published conditions: all six TI families reproduced within 2× (C2000 6.17 vs 6.19) and inside the 95% CI, AF exact, MTBF matches; RH850, LTC6811-1, ADuM141E, ADuM4135 not reproduced (different published basis). New coverage and calibration study (11e): upper 97.5% bound covers 99.8%; central 95% interval 94–96% once a test expects ≥ 0.1 failures but 37% below that; P(B outlasts A) Brier 0.12 (model-consistent) / 0.19 (realistic), overconfident for zero-failure pairs. `draw_library()` gains `ea_mode="fixed"` (Ea = 0.7). New `code/02_run_simulator.py` (asks for the operating temperature or profile and parts, prints all Mode 1/2 outputs; also one-command use) with `functions/interface.py`; run outputs git-ignored. Section 9's results script renumbered `06_results.py`. 94 tests pass. |
| 2026-10-31 | M6b: Mode 3 supplier selection (team scenario: a vehicle maker compares candidate suppliers tested at different temperatures, at its own condition, e.g. 1,000 h at 200 °C). New `functions/candidates.py` (`select()`), E15 (report FIT/MTTF → test evidence), E16 (P(best of k)), E17 (requirement R(mission) ≥ target with confidence), A11 (summary defaults: 60%, f = 0), A12 (Ea from the report, else the library median 0.7 with A2 spread). Skipped slots are left out of the system. Warranty exposure (E12) per candidate and per combination, with extra cost vs the best combination. Warnings above 150 °C and above a test temperature. Run script gains Mode 3 (interactive and `--candidates`); example input `data/examples/candidates_example.csv` uses real library data. 113 tests pass. |
| 2026-10-31 | Team decision (A13): Mode 3's required confidence is fixed at 95% and is no longer an input (removed from the prompt and `--confidence`). Explained why the MCUs fail the 200 °C example: at 200 °C, C2000 would need ~40× and RH850 ~99× more test device-hours to show R(1,000 h) ≥ 0.999 with 95% confidence; at 55 °C both pass. 113 tests pass. |
| 2026-10-31 | Mode 3 output now leads with reliability at the user's condition (new `reliability_table()`: AF, R(mission) with 95% CI, FIT, MTTF, B0.1 per candidate), for operating temperatures below or above each test temperature alike. Removed the "extrapolated upward" warning (AF < 1 above T_test is normal Arrhenius use); the > 150 °C remark is now a note. Lower bounds shown to 6 decimals so borderline pass/fail is visible. 113 tests pass. |
| 2026-10-31 | The simulator is for users' own inputs: result files from our test and validation runs on the original data (validation tables/figures, demo runs) are not committed; `code/03_validation.py` regenerates them. Mode 3 printed tables now show MTTF and B0.1 with 95% CIs and warranty failures next to cost. 114 tests pass. |
| 2026-10-31 | Team decisions: (1) users see only the supplier-selection simulator; the library is used to build and test it, and `evaluate()`/`compare()` remain only as the validation engine (Modes 1–2 removed from the run script); (2) warranty exposure without inputs the user may not know (A14): per 1,000 vehicles, unit prices from Sheet2 (new `data/prices.csv`, 30 parts + 6 slot averages; the current-sensor average has no listed rows), cost per failure = unit price (parts-only lower bound) unless a repair cost is given, total cost = purchase + warranty, lowest-cost combination reported. Run script rewritten: only temperature, mission hours and candidates are required; output is SUMMARY → key table → details on request. Arguments now `--temp --hours --candidates [--target --fleet --repair-cost --warranty-hours --details]`. 117 tests pass. |
| 2026-11-01 | M7a done. Team decisions: report analyses live apart from the simulator (`analysis/` → `reports/`); main condition 55 °C, 2,920 h, target 0.999; Financial Impacts deferred; a cited repair cost kept as a suggestion; costs per 1,000 vehicles only. New `analysis/01_preliminary_results.py`: Tables 1–4, Figures 1–3, temperature sweep, profile vs mean, sensitivity, `key_numbers.md` (results in Section 9). `select()` gains `ea_mode` (shared / independent / fixed) for the sensitivity. New `tests/test_analysis.py` (paired ratio: identical evidence → 1, known answer D_ti/D_alt). 120 tests pass. |
| 2026-11-01 | M7c: significance and confidence (Section 9b). Team decision: the Preliminary Results reports statistics about the simulator (verification and validation) and the statistics it produces; Financial Impacts and report writing are not planned for now. New `functions/significance.py` (E18 course maximum failure rate, E19 target test, E20 max demonstrated temperature, E21 exact two-rate test, one-sample t-test, Clopper-Pearson CI, bootstrap CI, MC error) with 15 tests; new `analysis/02_significance.py` (11 tables, 6 figures, `key_numbers_significance.md`). Key results: simulator = chi-square within 0.65%; vs published TI p = 0.42; all parts demonstrate the target at 55 °C; all-TI system demonstrated up to 95 °C; no supplier difference significant; profile effect 3.77× (2.33–6.46). 135 tests pass. |
| 2026-11-01 | Report figures redrawn with plotnine (ggplot grammar, as in the course's Python track) so the team can run and adapt them in Posit Cloud: new `analysis/plots.py` holds all 10 figures; both analysis scripts call it. Figure 2 split into 2a (failures vs temperature) and 2b (P(meets target) vs temperature), one axis each. `plotnine` added to requirements.txt. Numbers unchanged; 135 tests pass. |
| 2026-11-01 | v3 roadmap: rewritten to match the current design (v2 saved in `docs/roadmap_history/ROADMAP_v2_2026-11-01.md`). Sections 2, 3, 8, 10, 12, 13 rewritten: one user-facing simulator (`select()`), the library and `evaluate()`/`compare()` as the build-and-test base, cost model (Section 10, formerly Financial model), current code layout and milestones; Section 9 renamed Preliminary Results with 9b nested; 11c–11d merged as dropped; 'Mode' wording removed from assumptions and equations (numbers unchanged). Code comments, CLAUDE.md and the codebook updated to match. No numbers changed. |
| 2026-11-02 | M7b Financial Impacts. Team decisions: evaluate the supplier change (least reliable → recommended); 55 °C plus the 40/70/105 °C profile; parts-only repair cost; per 1,000 vehicles; drop the engineering-time benefit until a reduction can be measured (charter's 20% is a target; no published hours per evaluation). New `functions/finance.py` (E22 saving, E23 break-even repair cost, `qi_cost`) with 6 tests; `analysis/03_financial_impacts.py` (4 tables, 3 plotnine figures, `key_numbers_financial.md`); A15 (library prices incl. MCU family proxies) with an equal-MCU-price sensitivity. Results: saving $3,080 per 1,000 vehicles with Sheet2 prices; −$4,980 with equal MCU prices, break-even repair cost $148k (55 °C) / $23k (profile). $74.66/h verified on govinfo.gov. 141 tests pass. |
| 2026-11-02 | Team decision: keep RH850, LTC6811-1, ADuM141E and ADuM4135 in the library and label every result as demonstrated reliability from our table's test data (RH850 likely under-rated, ADI parts possibly over-rated). New `analysis/caveats.py`; the caveat heads all three key-numbers files; Sections 9, 10 and 14 updated. Numbers unchanged. |
| 2026-11-02 | Sources added for A2 (Ea 0.5–0.9 eV: SEMATECH 2000 failure-models report; Vigrass, Intersil/Renesas note, 0.7 eV default) and A7 (1 h/day: AAA Foundation American Driving Survey 2024, 60.4 min/day); both `[TODO]` tags removed. No numbers changed. |
| 2026-11-02 | Warranty exposure calculation written out step by step (E12, Section 10, code comments in `candidates.py` and `finance.py`, and `key_numbers_financial.md`). Calculation and numbers unchanged. |
| 2026-11-02 | Financial Impacts finalized (team decision): "repair" renamed "replacement" everywhere (`replacement_cost`, `--replacement-cost`); the equal-MCU-price sensitivity, the break-even output and all three financial figures dropped (no figure required); every reported number has median, SE and 95% CI. Tables now fin_1 to fin_3. Calculation and main-case numbers unchanged. |
| 2026-11-14 | **v4, after the instructors' feedback** (TA and professor, 2026-11-14; v3 saved as `docs/roadmap_history/ROADMAP_v3_2026-11-14.md` and git tag `v1-gamma-model`). Failure rate now the course's exponential estimate and chi-square CI (E4, A5): λ̂ = r/D (0.693/D at r = 0), lower bound 0 at r = 0 (a positive one covered the truth only 81% of the time); Monte Carlo draws, priors, P(best), P(outlasts) and calibration removed (`functions/simulator.py`, `code/03_validation.py` deleted). One baseline (55 °C, 2,920 h, Ea 0.7 eV, exponential); new single sensitivity table (Table 5) with the 2.5th/97.5th percentile reruns, Ea 0.5/0.9, temperature, profile, mission and the lognormal/Weibull alternatives (A16, E24–E26, `functions/life_models.py`). New Table 0 of calculated parameters (calculated values used). New Section 9c, data thresholds (E27–E29, `functions/planning.py`, Recitation 12 planning). New Figure 0 flowchart. Financial Impacts rerun at the bounds. Every Recitation 12 worked example is a test. Results: all parts meet the target; all-TI FIT 6.36; no supplier difference significant; 2× differences need ~20 failures per test; total saving $3,080. 127 tests pass. |
| 2026-11-15 | Simulator inputs (team decisions, step by step with the user): (1) **Ea option**: 0.7 eV, or a 0.5–0.9 eV range propagated by a Monte Carlo over Ea only (A2), shared or separate per part, with Ea and full-range columns and a target check at the unfavourable Ea; (2) **test groups**: a part may have several HTOL groups, D and r summed over them (E3; CSV rows with the same name, or asked interactively); (3) **temperature band** min–max replaces typed-in profiles (A3, E6), with the worst case at T_max. New `tests/test_new_inputs.py`; 137 tests pass. Reports not regenerated (they are written later). |
| 2026-11-16 | Simulator output (team decision): the summary shows only the three best combinations (most reliable by λ̂, safest by the 95% maximum rate, cheapest among those meeting the target) and the best part per slot, led by FIT with its 2.5th/97.5th percentile and failures per 1,000; R(mission), MTTF and B0.1 moved to --details and the CSVs; the full combination list is only saved to CSV. `select()` gains `picks` (`pick_combinations()`) and lists every combination by default. 137 tests pass. |
| 2026-11-16 | Output tidy-up after testing with made-up inputs (13 of 13 hand checks exact): numbers print readably (1,382, not 1.38e+03); a part whose report states its Ea shows "fixed (report Ea … eV)" in the Ea-range column; the details add each part's 60% upper bound FIT (`fit_upper_60`, the supplier convention, which reproduces a published FIT or MTTF input exactly), to be discussed in the reports. 140 tests pass. |
| 2026-11-16 | Life models in the simulator (internal, team decision: no built-in library; the three models are compared by the team, users see the exponential). `select()` gains `life_model` and `shape`; `functions/life_models.py` rewritten to fit each model to the same expected test failures μ = λD over the part's test groups (E24–E26: Weibayes for the Weibull, a numerical t50 for the lognormal; β = 1 reproduces the exponential exactly) and report the AFR over the mission. New internal `code/03_compare_life_models.py`. Why the exponential stays final: Lesson 12 conditions; SEMATECH only for the shape values. 141 tests pass. |
| 2026-11-16 | Polish, one item at a time. (1) Mission hours: 8-year source (secondary) and TI's 15-year / ~12% duty-cycle automotive mission profile (SPRABX4C) added to A7 as a report note. (2) Target: an under-1 ppm system target was checked and cannot be demonstrated by any library part or combination at 95% confidence, so 0.999 is kept as a labelled assumption with the ppm sources (A13). (3) Prices: an unpriced candidate always gets its slot's Sheet2 average (part-number matching removed; slot names matched ignoring case and spacing; A14). New `docs/report_draft_notes.md` for the second report (rough draft); Section 9 marked superseded. 8-year source: DOE AFDC (CAA 207(i)(2)); zero-defects definition and why HTOL tests can't demonstrate under 1 ppm added to the notes. 142 tests pass. |
| 2026-11-17 | Simulator polish: (1) quantity per slot (A10 now `[DECIDED]`): `select(..., quantities=)`, a prompt per slot, `--qty`, or a `qty_per_vehicle` column; λ_sys = Σ qλ, failures and costs × q, the per-part target check uses q. (2) Input notes: condition above a part's test temperature, test smaller than one AEC-Q100 lot (77 × 1,000 h), report value without a confidence level (60% assumed). (3) Mission hours default to 2,920 h (A7) with its sources in the prompt and summary; `--hours` optional. New `tests/test_quantity_warnings.py`; 156 tests pass. |
| 2026-11-17 | Quantity per candidate (team decision): each candidate keeps its own `qty_per_vehicle` (it may differ within a slot), so the "different quantities in one slot" error is removed; ask-me mode asks it per candidate; `--qty` fills blank rows. Ranking fix: candidates of a slot are ranked by FIT per vehicle (q × FIT), shown next to FIT per part, so the best-part table agrees with the combinations; with all quantities 1 the output is unchanged. 157 tests pass. |
| 2026-11-17 | Rough draft analysis (report 2), new folders only; the Preliminary Results and Financial Impacts files and scripts are restored to their committed (v3) state and left unchanged (`tests/test_analysis.py` skipped for them). New `analysis/rough_draft/` (case_study.py, 01_results.py, 02_financial_impacts.py) → `reports/rough_draft/` (Sections 9d, 10b); A17 case-study quantities, A18 recall model, A19 recall cost; E30 chance of a recall, E31 expected recall cost (`functions/finance.py`: recall_probability(), recall_risk(); combination_costs() now uses quantities); figures in `analysis/plots.py` (rd_*). New tests `tests/test_recall.py`, `tests/test_rough_draft.py`; 165 pass, 1 skipped. |
| 2026-12-02 | Validation check (rough-draft feedback A2), findings only: RH850's test data matches the Renesas report and its 0.0011 FIT is a process-level basic failure rate; the ADI parts' table sample sizes are 30–107× the basis their published FITs imply, and the LTC6811-1 FIT and MTBF contradict each other (Section 14; reasons in `supplier_check()`'s new `note` column). A17b (ADI parts as their published FIT) was tried and dropped before commit. |
| 2026-12-03 | Team decisions after the rough-draft feedback (`docs/model_changes.md` keeps the full before / after / why list). (1) A20: only the TI rows are model data; the library gains a `role` column (`model` / `reference only`, reason first in `flag`), `load_library(model_only=True)`, and `supplier_check()` reports the role. Model numbers are unchanged (the case study and report outputs are not rerun). (2) A1 reconfirmed: the exponential stays the decision model; the lognormal and Weibull become a visible model check (planned). (3) Planned: hypothetical suppliers, 3 per slot, drawn from a generated population built on the TI parts. 166 pass, 1 skipped. |
| 2026-12-03 | Hypothetical suppliers built (C5): new `functions/hypothetical.py`, `code/04_make_hypothetical_suppliers.py`, Section 4b, A21–A22, E32–E33; files `data/examples/hypothetical_suppliers.csv`, `data/examples/ti_and_hypothetical.csv`, `data/reference/hypothetical_truth.csv`. New `tests/test_hypothetical.py` (TI anchor known answer, population median/spread/95%-within-10×, Poisson mean, design shares, spread 0 and zero-anchor degenerate cases, one pick per third, fixed seed, truth not in the input, runs in `select()`). First result: all 18 true FITs inside their 95% intervals; the estimate picks the truly best in 2 of 6 slots (zero-failure tests). 173 pass, 1 skipped. |
| 2026-12-03 | Step 7 built (C8): new `functions/verdicts.py` (E34 slot tiers from the exact two-rate test, E35 combination comparison); `select()` adds `reliability_tier`, `reliability_verdict`, `top_tier_parts`, the `recommended` pick (A23) and `recommended_vs_most_reliable`; the summary leads with the recommended combination and a verdict per slot; the candidate table shows tiers, not ranks. Combination loop sped up (dict lookups, ~4× faster). Hypothetical suppliers: prices (A24), truth renamed `fit_true_55c` with `true_fit_at()`, `test_scale`. New `pick_study()` / `pick_study_summary()` and Section 11f: 0% false passes, 99%+ of claims correct at every test size; lowest estimate truly best 39% → 99% as tests grow 10,000×; recommended vs truly best combination median 0.015 failures per 1,000 vehicles. New `tests/test_verdicts.py`; 185 pass, 1 skipped. Rough-draft outputs unchanged. |
| 2026-12-03 | Input check (C9, A25, Section 5b): new `functions/input_checks.py`; `select()` checks every entry first, excludes unusable ones with the reason and runs the rest (it stops only if nothing is usable, listing every reason); new `Selection.input_report`, INPUT CHECK block in the summary, `<run>_input_check.csv`. Fixed: blank failures were read as 0. New checks: test data vs published value (> 2×, "reported differently"), FIT vs MTTF, percent confidence levels, unusual Ea / temperature, unknown columns, duplicates, bad numbers. New optional `basis` column. `read_candidates()` keeps every column. New `code/05_make_input_check_demo.py` → `data/examples/input_check_demo.csv` (real rows). New `tests/test_input_checks.py`; 197 pass, 1 skipped. |
| 2026-12-04 | Dashboard planned (no code yet): new `dashboard/` folder with PRD, simulator logic, design, architecture, phases and a ledger (`memory.md`). Team decisions: FastAPI + React on localhost first; parts entered one at a time with knobs; operating temperature per part (C10, planned A26/E36); series or parallel slots, i.e. how each component is connected in the system circuit, changing only the system reliability equation (C11, planned A27/E37–E38); Node.js, FastAPI and uvicorn installed inside `.venv`; top 3 circuits plus a scenario table with total cost; three plotnine figures. Numbers unchanged. |
| 2026-12-04 | Dashboard phase 1, calculation changes (C10, C11): A26/E36 operating temperature per part (`op_temp_c` on a candidate overrides the system condition; `select()` accepts `condition=None` when every part has one); A27/E37–E38 series or parallel slots (`select(..., arrangement={slot: 'series' or 'parallel'})`, new `functions/system.py`: system R with one parallel branch, equivalent FIT over the mission, 95% lower bound from the parts' 95% maxima, B0.1 solved numerically); new `functions/scenarios.py` (`part_preview()`, `system_scenarios()` with the dashboard's scenario order, top 3 circuits and quantities of interest, `reliability_curve()`). Input check accepts `op_temp_c`. With no `op_temp_c` and all slots in series every result is bit-for-bit unchanged (rough-draft tables identical). New `tests/test_system.py` (12 tests); 209 pass. |
| 2026-12-04 | Dashboard phase 2 (page shell with mock data): `dashboard/web/` (Vite + React, Node from `.venv`), `dashboard/api/serialize.py` (JSON for every route) and `make_mock.py` (mock data from the real simulator). Input check (A25): a candidate name already used in another slot is excluded, because `select()` keys results by name (found while building: one manufacturer in two slots overwrote itself); dashboard parts are named "manufacturer [slot]". Numbers unchanged; 210 Python and 14 front-end tests pass. |
| 2026-12-04 | Dashboard phase 3 (API and wiring): `dashboard/api/app.py` (FastAPI: `/api/health`, `/api/library`, `/api/preview`, `/api/evaluate`), `schemas.py` (request shapes only; values still go through the A25 input check). The page now calls the API (`VITE_MOCK=1` keeps mock mode). New `tests/test_dashboard_api.py` (5 tests: TI known answer 4.70 FIT, API equals `select()` and `system_scenarios()`, bad input). No method change; `requirements.txt` adds httpx for the tests. |
| 2026-12-04 | Dashboard phase 4 (circuits): `functions/scenarios.py` `circuit()` adds per-block hover numbers, the parallel branch's 95% lower bound (E37-E38 for the branch alone) and `stop_at`, where the drawing's current stops when a scenario misses the target (first series part that misses it alone, else the branch, else the system); `Circuits.jsx` draws the glow, pulse, flow and hover cards. No change to any result; 4 new tests in `tests/test_system.py`. |
| 2026-12-04 | Dashboard phase 5 (figures): `analysis/plots.py` gains the three dashboard figures (dark and light, SVG): (a) FIT per vehicle per part with the 95% interval and maximum vs the target, by tier (E34); (b) system R over hours for the top 3 with the 95% lower band (E37-E38); (c) total cost vs system 95% lower bound per scenario, recommended starred (A23). Served by `POST /api/figures` (`dashboard/api/serialize.py` `figures_payload()`). No change to any number; 1 new test in `tests/test_dashboard_api.py`. |
| 2026-12-04 | Dashboard phase 6 (polish): example systems served by `GET /api/examples` from `data/examples/` (hypothetical suppliers stay labelled); fleet size and replacement cost in the page (A14); the scenario table receives the first 200 scenarios with the full counts; `dashboard/README.md` with the examples' expected numbers, locked by a new test in `tests/test_dashboard_api.py`. No change to any result. |
| 2026-12-04 | Dashboard fixes before phase 7 (team decision): the target is fixed at 0.999 on the page (no control; `state.js` `TARGET_R`, old saved values replaced); the parts list drops the price and the verdict text, labels the FIT "est." (from test data) or "from published FIT" (only when the test data is incomplete; `evidence` now in the evaluate response) and puts input-check remarks behind a "! note" marker. No change to any result. |
| 2026-12-04 | Dashboard wording (team decision): explanation sentences removed from the page (the recommended rule stays behind a "?"), the change toast removed (`lib/changes.js` deleted), the summary trimmed to the three quantities with 95% CIs and one pass/fail badge, circuits show one R per block (lower bound in the hover card), the table uses Yes/No; figure captions kept. No change to any result. |
| 2026-12-04 | Dashboard error log: every API route logs an unexpected error with its traceback and the request to `dashboard/api/errors.log` (git-ignored) and answers a short 500; the page shows one line instead of the raw error. Added after one `/api/figures` failure that could not be reproduced. 1 new test (planted failure). No change to any result. |
| 2026-12-04 | Dashboard figure (b) (rough-draft feedback A6): the R-over-hours plot is replaced by a scenario × slot heatmap (`dash_fig_b_heatmap`, `serialize.heat_table`): one row per scenario (first 30), one column per slot plus the system, colour = FIT per vehicle (log scale), red outline = below the target (E38). Figures route returns `heatmap_svg`. 1 new test (row cap, short names). No change to any result. |
| 2026-12-04 | Dashboard figure (c) (team decision): the cost scatter with 95% interval bars is replaced by a reliability vs cost trade-off curve: every scenario faded, the scenarios no other scenario beats on both (95% lower bound on R(mission), A13, and total cost, A14) joined and numbered, recommended (A23) = star. New `functions/scenarios.py best_tradeoff()` (display only) with 1 test; cost axis labels get decimals when the spread is small. Cost intervals stay in the table and summary. No change to any result. |
| 2026-12-04 | Dashboard cost (team decision, A28): a warranty failure costs a $520 field repair (was the part's unit price) and the expected recall cost (E30-E31, A18 k = 10 in 100,000 vehicles) is added to the total, still per 1,000 vehicles. `select(..., recall=...)` (opt-in: CLI and report analyses unchanged), `system_scenarios()` turns both on; the summary shows parts / repairs / recall risk. 5 new tests (`tests/test_recall_cost.py`, incl. a cross-check with `finance.recall_risk`). README totals: $62,348 / $64,541 / $46,308 (were $62,340 / $64,530 / $46,300); recommended scenarios unchanged. |
| 2026-12-04 | Dashboard figure (c) with recall cost: costs form bands (a recall is close to all-or-nothing), so the cost axis is logarithmic when costs span more than 2x, each band is named by its expected number of recall campaigns (new scenario column `expected_recalls_*` = Σ P(recall), tested against `finance.recall_risk`), and only the curve ends are numbered. No change to any result. |
| 2026-12-04 | Dashboard example "Trade-off demo" (`data/examples/trade_off_demo.csv`): 11 rows of `ti_and_hypothetical.csv` (3 real TI, 8 hypothetical; no new data) giving 24 scenarios, 14 meeting the target, three recall bands, so every figure is readable. Locked by `tests/test_dashboard_api.py`. No change to any result. |
| 2026-12-04 | Hours powered per part (team decision, A29, E39, C13): `hours_powered` on a candidate (default the mission); `select()` keeps the FIT per powered hour and uses λ·t_i/T for every vehicle-level number (`sel.lam`); input check refuses hours ≤ 0; a slot whose candidates differ gets a note. Dashboard: the System card is one line (mission hours, fleet and repair cost), and the part form has an "Hours powered" knob (blank = same as the mission). 4 tests (`tests/test_hours_powered.py`) + 1 front-end test; every existing number unchanged. |
| 2026-12-04 | Trade-off demo gets illustrative hours powered (A29, team decision): AFE, isolator, temperature sensor and current sensor 5,840 h (mission + 1 h/day charging x 8 years; an assumption, stated in the file), MCU and gate driver the mission. Now 24 scenarios, 12 meeting the target, recall bands 4 / 14 / 6; recommended unchanged (95% lower bound 0.9998104, $60,384 per 1,000 vehicles). |
| 2026-12-04 | Dashboard layout for long inputs: the parts list has one row per component that opens to show its parts ("N parts", with a "!" flag when one has a note or is excluded), and the scenario table shows the first 3 with a "Show all scenarios (N)" button. No change to any result. |
| 2026-12-04 | Dashboard: plain text under the parts list ("What is the problem?", "How do we solve it?" in 7 steps, no names) and a "Who we are" list with the team's photos (`dashboard/web/public/team/`, 240 px, no metadata), departments and programs. No change to any result. |
| 2026-12-04 | Dashboard wording: "System R" replaces "R(mission)" / "Reliability, T h" (summary, table, figure (c)); a part's own value is "R". The parts / repairs / recall risk line under the total cost is removed; its "?" stays. No change to any result. |
| 2026-12-04 | Dashboard look (team decision): engineering-desktop styling in `dashboard/web/src/styles.css`, light and dark: blue title bar, grey titled frames on white panes, square controls, gridded tables with a yellow recommended row, one blue accent (#0072BD), Segoe UI and Consolas, glows removed. Layout unchanged; text contrast checked at 4.5:1 or more in both themes. No change to any result. |
| 2026-12-04 | Dashboard figures restyled to the engineering-desktop look (`analysis/plots.py` DASH and `dash_theme`: boxed axes, light grid, blue / orange / yellow-brown; dashboard figures only, report figures unchanged) and shown as three small cards that open full size in a pop-up (`Figures.jsx`, a modal dialog). `tests/test_dashboard_api.py` checks the new dark background; saved mock figures refreshed. No change to any result. |
| 2026-12-06 | Final report started: `reports/final_report/README.md` holds the outline, the feedback items each section must fix (`docs/feedback_rough_draft.md`), the model changes C1–C13 to report, and the folders the analysis scripts will fill. No change to any result. |
