# Final report

Everything for the third and last TASER-EV report lives here. The report builds on three things:

1. **The instructor's feedback on the rough draft** (graded 4.5 / 5): every item is a checkbox in
   [`docs/feedback_rough_draft.md`](../../docs/feedback_rough_draft.md) (A model, B framing, C SIPOC and
   process map, D math and definitions, E style).
2. **What we changed in the model since the rough draft**: C1–C13 in
   [`docs/model_changes.md`](../../docs/model_changes.md), each with before / after / why.
3. **The final website**: the dashboard in [`dashboard/`](../../dashboard/README.md), which calls the same
   `select()` as the report.

The Word file is written outside the repo (project deliverables folder), like the earlier reports. This
folder holds what the report is built from: the plan below, the key-numbers files, tables and figures.

## What goes in this folder

| Path | What | Made by |
|---|---|---|
| `README.md` | This plan and the checklist | by hand |
| `results/key_numbers.md` | Every number the Results section quotes, with its 2.5th–97.5th band | `analysis/final_report/01_results.py` (to write) |
| `results/tables/`, `results/figures/` | Report tables (CSV) and plotnine figures | same script |
| `financial/key_numbers_financial.md` | Financial Impacts numbers: repair cost, recall risk, cost of poor quality | `analysis/final_report/02_financial_impacts.py` (to write) |
| `financial/tables/`, `financial/figures/` | Financial tables and figures | same script |
| `dashboard/` | Screenshots of the website for the Implementation section | by hand |

Rules, as for the earlier reports: numbers come only from `functions/` (no number typed by hand), every
figure is plotnine in `analysis/plots.py`, every statistic has a test, the Word file stays outside the repo.

## Outline and what each section must fix

Course structure, in the order the instructor asked for. Feedback items in brackets.

| # | Section | Must do | Sources |
|---|---|---|---|
| 1 | Introduction and problem statement | One crisp paragraph with numbers [B2]; business case with dollars [B3]; what is different about our project, for EV electronics [B5]; our product serves engineers [B6]; the value against current practice [A12] | rough draft 1.1–1.3; `docs/report_draft_notes.md` |
| 2 | Charter and goal | Charter on one page [B4]; a goal for this term that the project actually achieves [B1]; one testable research question [B7] | rough draft charter |
| 3 | Background literature | Before the SIPOC and process map [B8]; cite the Arrhenius-average studies [D5]; name JESD85A and state the lognormal and Weibull shapes [D6] | `docs/report_draft_notes.md` |
| 4 | SIPOC, process map, VOC | SIPOC and process map about the product: HTOL test → datasheet FIT → OEM selection → vehicle → field failures, warranty, recall, with where TASER-EV enters [C1]; walk through the map [C2]; more needs and measurable measures in the VOC tree [C3]; define hours per evaluation [A13] | rough draft section 2 |
| 5 | Data | Sources with access dates and why they are reputable [D8]; n for the usable parts [D9]; only TI test data is model data, hypothetical suppliers for the comparison [C1, C5] | `data/codebook.md`; C1, C5 |
| 6 | Methods | Methods list moved here [B9]; equations on their own numbered lines, no underscores [D1, D2]; who calculated the rates [D3]; the zero-failure formula −ln(α)/(n·T·AF) [A1]; reliability block diagram of the 6 slots [A8]; why Ea 0.7 eV, 2,920 h and the target [D7]; goodness-of-fit text and why lognormal and Weibull are a check [C4]; Monte Carlo details [A3]; better-or-tied [C8]; per-part temperature, series / parallel, hours powered [C10, C11, C13]; input check [C9] | ROADMAP A#, E#; C4, C8–C13 |
| 7 | Results | Lead with the best combination and its numbers [B10]; one-line purpose before each subsection [B12]; parts figure sorted by FIT with a takeaway [A7]; heatmap of the combinations [A6]; units: FIT is a rate, failures are a count [A11]; what matters most, ranked [A4]; sensitivity with the other combinations' range [A5] | `results/` |
| 8 | Validation | TI rows reproduce; n, t, f in the table; why RH850 and ADI do not, in one sentence [A2, C2]; known-truth coverage [C6] | C2, C6 |
| 9 | Financial impacts | Equations E12, E30, E31 written out and how the bounds are made [A10]; recall band 2.5th–97.5th [A9]; electronics recall cost ~$520 instead of $440 / Ford [A14] | `financial/`; A28 |
| 10 | Implementation: the website | What the dashboard does, with screenshots; same `select()` as the report; how to run it | `dashboard/README.md` |
| 11 | Discussion | Starts with the result; the validation exercise labelled as such [B10] | |
| 12 | Limitations | Zero failures, the parts that do not reproduce, assumed quantities and hours [B11] | C1, C2 |
| 13 | Summary, references | No course references in the text [D10] | |

Style for the whole report [E1–E5]: 12 pt, numerals ("6 slots"), no contractions, "our simulator", every
acronym defined on first use [D4], every chart with its goal, takeaway and 2.5th–97.5th band.

## Status

- [x] Folder and plan (2026-12-06)
- [ ] Recall cost for the report analyses switched to the built-up electronics cost [A14]
- [ ] `analysis/final_report/01_results.py` and `results/key_numbers.md`
- [ ] `analysis/final_report/02_financial_impacts.py` and `financial/key_numbers_financial.md`
- [ ] Dashboard screenshots
- [ ] Draft text, section by section, checked against `docs/feedback_rough_draft.md`
