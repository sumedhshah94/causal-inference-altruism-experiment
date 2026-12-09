# Motivating Altruistic Behavior: A Causal Inference Experiment

**TL;DR:** In a randomized experiment (n=300), telling participants their puzzle work would help students did not significantly change how many puzzles they completed or how accurately. This is a null result, reported with a power analysis and limitations.

Team project (Berkeley MIDS W241, Experiments and Causal Inference) by Sumedh Shah, Devashish Kulkarni, and Ryan Wilson. Forked from drkulkarni236/W241FinalProject_AltruisticBehavior.

**My contribution:** regression modeling and statistical inference in R, including treatment effect estimation, a heterogeneous treatment effect test by ethnicity, and interpretation of the null result and limitations.

## Research question

Can we motivate altruistic behavior by outlining clear benefits for others?

We hypothesized that participants given altruistic survey instructions would attempt more puzzles than participants given general instructions. We also hypothesized that participants of Asian ethnicity — from more collectivist cultures — would complete more puzzles under treatment, and we tested for that heterogeneous treatment effect.

## Experiment

- **Design:** Posttest-only control group design. Participants were randomly assigned to treatment or control by Qualtrics.
- **Participants:** 300 recruited through Prolific, Nov 17, 2022. Mean age ~30. Paid ~$1.00 each (Prolific's recommended $12.00/hr rate, ~5 minutes), plus a raffle for two $50 Amazon gift cards for participants who answered all puzzles correctly.
- **Task:** Five "Factor 24" puzzles in 4 minutes — use addition, subtraction, multiplication, and/or division on four 1-digit numbers to make 24. Puzzles increased in difficulty; participants could answer in any order.
- **Treatment:** The treatment added a statement about the task's benefit for elementary and middle school students. The exact prompts are below — the treatment prompt differs from the control in three places: an ed-tech cover story, a line about training an algorithm to give students real-time feedback, and a line about why answering all 5 puzzles helps.
- **Outcomes:** Number of puzzles completed, and accuracy (fraction of attempted puzzles answered correctly). Age, sex, and ethnicity were recorded as covariates.
- **Power analysis:** Done before the experiment across three effect-size/dispersion scenarios. A sample of at least 75 was needed for 0.8 power in the worst-case scenario; the study recruited 300.

![Experiment flow diagram — posttest-only control group design: recruitment (n = 300), randomization, treatment (n = 150) and control (n = 150), then measurement in both groups. Figure 3 in the final report.](assets/w241_experiment_flow.png)

*Figure 3 from the final report. Note: the diagram shows 150 per group as recruited; the analysis sample is n = 301 (151 control, 150 treatment) after cleaning — see Reproduce this.*

### Survey prompts (verbatim, Figure 1 in the final report)

**Control prompt:**
> Thank you for participating in our survey. We are asking that you complete up to 5 puzzles in 4 minutes. If you correctly answer all 5 puzzles, you will be entered into a raffle to win a $50 Amazon gift card.

**Treatment prompt:**
> Thank you for participating in our survey. We work in ed-tech and are developing a natural language processing math app for elementary and middle school mathematics. Your responses will help us train our algorithm to help provide real time feedback to students as they work on our platform. We are asking to complete up to 5 puzzles in 4 minutes. Answering all 5 puzzles will provide us a diverse set of responses to provide meaningful feedback to the students using our platform. If you answer all 5 puzzles correctly, you will also be entered into a raffle to win a $50 Amazon gift card.

## Analysis

- **Balance check:** compared age, sex, and ethnicity distributions across treatment and control to verify randomization.
- **Models:** for each outcome, (1) treatment only, (2) treatment plus covariates (age, sex, ethnicity), and (3) treatment plus covariates plus a treatment × Asian-ethnicity interaction to test the hypothesized heterogeneous effect. All models use robust standard errors.
- **Exploratory:** chi-squared goodness-of-fit test on the number of participants completing all 5 puzzles in each group.

## Results

The main finding is a null result: no statistically significant average treatment effect on either outcome.

| Outcome | Control baseline | Estimated effect | 95% CI | p-value |
|---|---|---|---|---|
| Puzzles completed | 3.60 | -0.196 | [-0.47, +0.08] | 0.17 |
| Accuracy | 71.9% | +4.3 pp | [-2.8 pp, +11.5 pp] | 0.23 |

Estimates are from the treatment-only models (model 1), n = 301, with robust (HC1) standard errors: 0.14 puzzles for puzzles completed, 3.6 pp for accuracy. The confidence intervals rule out a +0.5 puzzle benefit — the low-effect scenario the power analysis was designed around — and accuracy gains above +11.5 pp, as well as effects below -0.47 puzzles / -2.8 pp.

- No statistically significant heterogeneous treatment effect was detected by ethnicity (Asian vs. non-Asian). The Asian subgroup was small (n = 33; 16 treatment, 17 control), so this test had limited power. Interaction terms: -0.29 puzzles, p = 0.45; -6.1 pp accuracy, p = 0.54.
- Exploratory: fewer treatment participants completed all 5 puzzles (29 vs. 43, p = 0.099, exploratory, not significant at the 5% level), while more completed 2–4, which suggests a possible speed-versus-care tradeoff worth testing.
- Age, sex, and ethnicity did not materially change the treatment estimates. Asian participants were more accurate overall (+8.8 pp in the covariate model, p = 0.087; +11.8 pp in the interaction model, p = 0.075) — a small subgroup (n = 33), significant only at the 10% level, not at 5%.

## Limitations and future work

- The outcome variables may not have captured the effect: a measure like enjoyment of the task, or scoring harder puzzles higher, might have shown a difference the completion/accuracy measures missed.
- Prolific participants do many surveys in a row and may not read the treatment prompt carefully. Recruiting in person, where the altruistic framing could be delivered directly, might make the treatment more impactful.
- A guaranteed reward (rather than a raffle) for completing all puzzles correctly could sharpen the contrast between the financial motivation in control and the altruistic motivation in treatment.
- The 4-minute time limit worked fairly well, but further piloting could find a better balance between completing puzzles and solving them correctly.

## Reports and Presentation

- [Final project report (PDF)](W241%20Final%20Project%20Report.pdf)
- [Data analysis (PDF)](DataAnalysis.pdf)
- [Power analysis (PDF)](PowerAnalysis.pdf)

## Reproduce this

### Setup

No R version is pinned in this repo (no `renv.lock` or `DESCRIPTION`), so use a
current R with RStudio / R Markdown. Install the packages both `.Rmd` files load:

```r
install.packages(c("data.table", "sandwich", "lmtest", "stargazer", "ggplot2", "knitr"))
```

`EDA.ipynb` is Python only (pandas, NumPy, Matplotlib, Seaborn) — optional, see below.

### Run order

1. **Power analysis first** — knit `PowerAnalysis.Rmd` (dated Sep 29, 2022).
   This ran *before* the experiment. It uses simulated data only — 1,000
   simulated participants, 1,000 simulations per sample size, across the three
   effect-size / dispersion scenarios in the file — and produces the power curves.
   It reads no CSV.
2. **Data analysis second** — knit `DataAnalysis.Rmd` (dated Nov 27, 2022).
   This reads `w241_project_dataset.csv`, cleans it, and runs the regressions
   with heteroskedasticity-robust standard errors (`vcovHC`, HC1 via `sandwich`).
   Both files set `set.seed(42)`.
3. **EDA (optional)** — run `EDA.ipynb` last. It reads
   `w241_updated_dataset.csv`, the cleaned file produced in step 2.

Knit in RStudio, or from R with `rmarkdown::render("PowerAnalysis.Rmd")` and
`rmarkdown::render("DataAnalysis.Rmd")`. Output is PDF in both cases.

### The two CSVs

| | `w241_project_dataset.csv` | `w241_updated_dataset.csv` |
|---|---|---|
| Rows | 302 responses | 301 responses |
| Columns | `PROLIFIC_PID, treatment, age, sex, ethnicity, score, num_completed` | `treatment, age, sex, ethnicityAsian, num_completed, accuracy` |
| What it is | Raw Prolific export | Cleaned analysis file |

The cleaning in `DataAnalysis.Rmd` does three things: drops rows with missing
values, replaces `DATA_EXPIRED` / `CONSENT_REVOKED` with `NA`, and derives two
new columns — `accuracy = score / num_completed` (0 if none completed) and
`ethnicityAsian` (1 = Asian, 0 = non-Asian). It drops `PROLIFIC_PID` and `score`,
which are no longer needed once accuracy is computed.

One caveat if you re-run it: the `write.csv()` line that would regenerate
`w241_updated_dataset.csv` is commented out in `DataAnalysis.Rmd`, and it
points to a hardcoded `/home/rstudio/W241FinalProject/` path. Re-knitting
reproduces the tables and figures, but it will not overwrite the updated CSV
unless you uncomment that line and point it at this folder.

Note: `DataAnalysis.pdf` in this repo is an older exploratory version — it runs
extra `score` regressions and contains no accuracy regressions. The results
table above is from the treatment-only models in `DataAnalysis.Rmd`, recomputed
on the shipped CSVs (n = 301, HC1 robust SEs), which match the final report's
point estimates (-0.196 puzzles, +4.3 pp accuracy).

## Repository Structure

- `W241 Final Project Report.pdf` — full final report
- `DataAnalysis.Rmd` / `DataAnalysis.pdf` — analysis in R (regressions with robust standard errors, covariate balance, outcome distributions)
- `PowerAnalysis.Rmd` / `PowerAnalysis.pdf` — pre-experiment power analysis across three scenarios
- `EDA.ipynb` — exploratory data analysis
- `w241_project_dataset.csv` — survey responses from Prolific (treatment, age, sex, ethnicity, score, puzzles completed)
- `w241_updated_dataset.csv` — updated dataset used in later analysis
