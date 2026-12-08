# Motivating Altruistic Behavior Through Surveys

Team project for Berkeley MIDS W241 (Experiments and Causal Inference), Fall 2022.
Team: Sumedh Shah, Devashish Kulkarni, Ryan Wilson.

Can altruistic behavior be motivated by outlining clear benefits for others? This project tests that question with a randomized experiment: participants solve puzzles for a financial reward, and the treatment group is told their work helps elementary and middle school students.

## Research question

Can we motivate altruistic behavior by outlining clear benefits for others?

We hypothesized that participants given altruistic survey instructions would attempt more puzzles than participants given general instructions. We also hypothesized that participants of Asian ethnicity — from more collectivist cultures — would complete more puzzles under treatment, and we tested for that heterogeneous treatment effect.

## Experiment

- **Design:** Posttest-only control group design. Participants were randomly assigned to treatment or control by Qualtrics.
- **Participants:** 300 recruited through Prolific, Nov 17, 2022. Mean age ~30. Paid ~$1.00 each (Prolific's recommended $12.00/hr rate, ~5 minutes), plus a raffle for two $50 Amazon gift cards for participants who answered all puzzles correctly.
- **Task:** Five "Factor 24" puzzles in 4 minutes — use addition, subtraction, multiplication, and/or division on four 1-digit numbers to make 24. Puzzles increased in difficulty; participants could answer in any order.
- **Treatment:** The treatment group's instructions included a statement on the benefit of the task for elementary and middle school students. The control group's instructions had no such statement. Everything else was identical.
- **Outcomes:** Number of puzzles completed, and accuracy (fraction of attempted puzzles answered correctly). Age, sex, and ethnicity were recorded as covariates.
- **Power analysis:** Done before the experiment across three effect-size/dispersion scenarios. A sample of at least 75 was needed for 0.8 power in the worst-case scenario; the study recruited 300.

## Results

No statistically significant average treatment effect on either outcome — the honest headline of this project is a null result.

- **Puzzles completed:** Average treatment effect −0.196 puzzles (not significant), against a baseline of 3.60 puzzles completed.
- **Accuracy:** Average treatment effect +4.3 percentage points (not significant), against a baseline accuracy of 71.9%.
- **An interesting pattern underneath the null:** More participants in the control group completed all 5 puzzles (43 vs. 29 in treatment; chi-squared p = 0.099 for that split), while more treatment participants completed 2, 3, or 4 puzzles. One reading: control participants pushed to finish everything for the raffle, while treatment participants took more care on the puzzles they did attempt.
- **Covariates:** Age, sex, and ethnicity added almost no explained variance. Participants of Asian ethnicity answered more accurately overall (+8.8 to +11.8 percentage points, p < 0.1), but there was no heterogeneous treatment effect for Asian participants — contrary to the hypothesis.

## Limitations and future work

- The outcome variables may not have captured the effect: a measure like enjoyment of the task, or scoring harder puzzles higher, might have shown a difference the completion/accuracy measures missed.
- Prolific participants do many surveys in a row and may not read the treatment prompt carefully. Recruiting in person, where the altruistic framing could be delivered directly, might make the treatment more impactful.
- A guaranteed reward (rather than a raffle) for completing all puzzles correctly could sharpen the contrast between the financial motivation in control and the altruistic motivation in treatment.
- The 4-minute time limit worked fairly well, but further piloting could find a better balance between completing puzzles and solving them correctly.

## Reports

- [Final project report (PDF)](W241%20Final%20Project%20Report.pdf)
- [Data analysis (PDF)](DataAnalysis.pdf)
- [Power analysis (PDF)](PowerAnalysis.pdf)

## Files in this repo

- `W241 Final Project Report.pdf` — full final report
- `DataAnalysis.Rmd` / `DataAnalysis.pdf` — analysis in R (regressions with robust standard errors, covariate balance, outcome distributions)
- `PowerAnalysis.Rmd` / `PowerAnalysis.pdf` — pre-experiment power analysis across three scenarios
- `EDA.ipynb` — exploratory data analysis
- `w241_project_dataset.csv` — survey responses from Prolific (treatment, age, sex, ethnicity, score, puzzles completed)
- `w241_updated_dataset.csv` — updated dataset used in later analysis
