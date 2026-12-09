# Motivating Altruistic Behavior: A Causal Inference Experiment

**TL;DR:** A randomized controlled experiment (n = 301 analyzed) investigating whether altruistic messaging influences task completion and accuracy. Telling participants their work would help elementary and middle school students did not significantly change puzzle completion (−0.20 puzzles, 95% CI [−0.47, +0.08], p = 0.17) or accuracy (+4.3 percentage points, 95% CI [−2.8 pp, +11.5 pp], p = 0.23). Regression analysis with robust standard errors detected no statistically significant average treatment effects.

Team project (Berkeley MIDS W241, Experiments and Causal Inference) by Sumedh Shah, Devashish Kulkarni, and Ryan Wilson. Forked from drkulkarni236/W241FinalProject_AltruisticBehavior.

**My contribution:** regression modeling and statistical inference in R, including treatment effect estimation, a heterogeneous treatment effect test by ethnicity, and interpretation of the null result and limitations.

## Research question & Hypothesis

Can we motivate altruistic behavior by outlining clear benefits for others?

We hypothesized that participants given altruistic survey instructions would attempt more puzzles than participants given general instructions. Motivated by prior research on collectivism and altruistic behavior, we also explored whether treatment effects differed by ethnicity, recognizing that ethnicity is an imperfect proxy for cultural orientation.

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

- **Balance check:** compared age, sex, and ethnicity distributions across treatment and control to assess covariate balance following randomization.
- **Models:** for each outcome, (1) treatment only, (2) treatment plus covariates (age, sex, ethnicity), and (3) treatment plus covariates plus a treatment × Asian-ethnicity interaction to test the hypothesized heterogeneous effect. All models use robust standard errors (HC1). Treatment-only models use n = 301; covariate models use n = 298 after dropping 3 rows with missing age/sex.
- **Exploratory:** chi-squared goodness-of-fit test on the number of participants completing all 5 puzzles in each group.

## Results

The experiment did not detect a statistically significant average treatment effect on either primary outcome.

| Outcome | Control baseline | Estimated effect | 95% CI | p-value |
|---|---|---|---|---|
| Puzzles completed | 3.60 | -0.196 | [-0.47, +0.08] | 0.17 |
| Accuracy | 71.9% | +4.3 pp | [-2.8 pp, +11.5 pp] | 0.23 |

Estimates are from the treatment-only models (model 1), n = 301, with robust (HC1) standard errors: 0.14 puzzles for puzzles completed, 3.6 pp for accuracy. The 95% confidence interval excludes the hypothesized +0.5 puzzle benefit — the low-effect scenario the power analysis was designed around — and accuracy gains above +11.5 pp, as well as effects below -0.47 puzzles / -2.8 pp.

- No statistically significant heterogeneous treatment effect was detected by ethnicity (Asian vs. non-Asian). The Asian subgroup size was small (n = 33; 16 treatment, 17 control), so this test may have limited statistical power. Interaction terms: -0.29 puzzles, p = 0.45; -6.1 pp accuracy, p = 0.54.
- Exploratory: fewer treatment participants completed all 5 puzzles (29 vs. 43, p = 0.099, exploratory, not significant at the 5% level), while more completed 2–4, which suggests a possible speed-versus-care tradeoff worth testing.
- Age, sex, and ethnicity did not materially change the treatment estimates. Exploratory regression estimates suggested higher accuracy among Asian participants (+8.8 pp in the covariate model, p = 0.087; +11.8 pp in the interaction model, p = 0.075) — a small subgroup (n = 33), significant only at the 10% level, not at 5%.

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

The analysis uses R and R Markdown. The original R version
and package versions were not pinned.

Install the required packages:

```r
install.packages(c(
  "data.table", "sandwich", "lmtest", "stargazer",
  "ggplot2", "knitr", "rmarkdown"
))
```

PDF rendering requires a LaTeX installation, such as TinyTeX:

```r
install.packages("tinytex")
tinytex::install_tinytex()
```

Alternatively, render the notebooks to HTML.

### Run Order

1. **PowerAnalysis.Rmd** — Pre-experiment simulation-based
   power analysis across three effect-size scenarios.
2. **DataAnalysis.Rmd** — Data cleaning, covariate balance
   assessment, regression modeling, and treatment effect
   estimation using HC1 robust standard errors.
3. **EDA.ipynb (optional)** — Exploratory analysis of the
   cleaned dataset using Python.

Both R Markdown files use `set.seed(42)`.

Run from RStudio or render directly from R:

```r
rmarkdown::render("PowerAnalysis.Rmd")
rmarkdown::render("DataAnalysis.Rmd")
```

### Sample Size

The original recruitment target was 300 participants.
The historical dataset contained **303 responses** — verified by counting
rows and distinct `PROLIFIC_PID` values (303 distinct, no duplicates).
An earlier version of this README said 302; that was a miscount.

- 303 responses received (152 control, 151 treatment)
- − 2 rows with all demographics missing (`NA` age/sex/ethnicity)
- **= 301 analyzed (151 control, 150 treatment)**

The reason for the 3 additional responses over the 300 target could not be
verified from the available recruitment records.

### Data quality note — revision pending

A reproducibility review found a data-handling issue in the original
analysis, and it is not yet fixed in the files in this repo.

The raw file contains 11 rows flagged by Prolific in the age, sex, and/or
ethnicity columns: 10 `DATA_EXPIRED` (5 control, 5 treatment) and
1 `CONSENT_REVOKED` (1 treatment). The current cleaning code replaces
those values with `NA` after `na.omit()`, so the flagged rows keep their
outcome data and are included in the n = 301 analysis above. The raw file
also contains `PROLIFIC_PID` for all 303 participants.

Revised estimates excluding those 11 rows, and a de-identified dataset
without participant identifiers, are pending. The Results section above
is the original n = 301 version, not a revised version.

### Regenerating the cleaned dataset

In `DataAnalysis.Rmd` as shipped, the CSV export is commented out and
points to a hardcoded path (`/home/rstudio/W241FinalProject/`). To
regenerate the cleaned dataset, uncomment it and use a relative path:

```r
write.csv(d, file = "w241_updated_dataset.csv", row.names = FALSE)
```

`row.names = FALSE` matters: the shipped `w241_updated_dataset.csv` has a
leading `Unnamed: 0` column, which is the row names `write.csv()` adds by
default.

### Historical Analysis Files

`DataAnalysis.pdf` represents an earlier exploratory analysis and does not
contain the final accuracy regressions. Refer to `DataAnalysis.Rmd` for the
updated methodology.

## Repository Structure

- `W241 Final Project Report.pdf` — full final report
- `DataAnalysis.Rmd` / `DataAnalysis.pdf` — analysis in R (regressions with robust standard errors, covariate balance, outcome distributions)
- `PowerAnalysis.Rmd` / `PowerAnalysis.pdf` — pre-experiment power analysis across three scenarios
- `EDA.ipynb` — exploratory data analysis
- `w241_project_dataset.csv` — survey responses from Prolific (treatment, age, sex, ethnicity, score, puzzles completed) — contains `PROLIFIC_PID`; see Data quality note above
- `w241_updated_dataset.csv` — updated dataset used in later analysis
