---
title: "Bayesian Modeling of Social Media Use and Productivity"
excerpt: "Team course project (Bayesian Statistics, Rice University). Bayesian linear regression with conjugate Normal–Inverse-Gamma priors, asking how social media use, sleep, stress and job satisfaction relate to people's actual and perceived productivity.<br/><img src='/images/projects/bayesian-social-media-forest.jpg'>"
collection: portfolio
kind: project
permalink: /projects/bayesian-social-media-productivity/
---

<a href="https://github.com/LitingKu/bayesian-social-media-productivity" target="_blank">Code on GitHub</a> · <a href="/files/Bayesian_Social_Media_Productivity_report.pdf" target="_blank">Report (PDF)</a>

*Team project, STAT 525 Bayesian Statistics, Rice University, Fall 2025. With Yung-Han Chang, Tianyi Chu and Yifan Yi.*

## Question

Research is divided on whether social media helps or hurts productivity: some studies find it distracts people, while others find it can improve communication and engagement at work. This project asked:

1. **Which factors**, among digital habits, sleep, stress, job characteristics and demographics, are most strongly associated with productivity?
2. **Do they differ** between *actual* productivity and how productive people *feel*?

## Data

- **Source:** the Social Media vs Productivity dataset (Kaggle), with **30,000 simulated records** designed to mimic the behavior, work and lifestyle patterns of a modern working population.
- **Variables:** demographics (age, gender, job type), digital behavior (daily social media time, notifications, screen time before sleep), well-being (sleep, stress, burnout days, job satisfaction) and two outcomes: **actual** and **perceived** productivity scores.
- **Preprocessing:** median imputation of missing values; log transformations for skewed screen-time variables; quadratic terms for sleep and work hours, where GAM checks showed that both too little and too much were linked to lower productivity.

<img src="/images/projects/bayesian-social-media-groups.jpg" alt="Sleep hours, stress level, daily social media time and job satisfaction by gender across job types">
<span style="font-size:0.85em;color:#7a7a7a;">Distributions of (a) sleep hours, (b) stress level, (c) daily social media time and (d) job satisfaction by gender across job types.</span>

## Model

- **Bayesian linear regression**, fit separately for actual and perceived productivity, with **conjugate Normal–Inverse-Gamma priors**: Normal priors on the regression coefficients and an Inverse-Gamma prior on the residual variance, both weakly informative so the data drive the inference.
- **Fitting:** MCMC sampling with `MCMCpack::MCMCregress` in R.
- **Inference:** posterior means and 95% credible intervals for every predictor, and the **posterior predictive distribution** of productivity for a representative new person.
- **Sensitivity:** models with interaction terms (social media time × job satisfaction, stress × sleep).

## Results

<img src="/images/projects/bayesian-social-media-forest.jpg" alt="Forest plot of posterior means and 95% credible intervals for actual and perceived productivity">
<span style="font-size:0.85em;color:#7a7a7a;">Posterior means and 95% credible intervals. Green: credible interval above zero; orange: below zero; gray: includes zero.</span>

- **Job satisfaction was by far the strongest predictor** of both actual and perceived productivity, with its credible interval well above zero.
- **Digital habits mattered less than expected:** social media time, notifications and screen time before sleep had credible intervals that included zero for actual productivity.
- **Feeling productive differed from being productive:** for *perceived* productivity only, more social media time and male gender had small negative effects. These people rated themselves as less productive even though their measured productivity did not differ.
- **Interactions did not add much:** neither interaction term was meaningful, so the effects in this dataset appear largely additive.

<img src="/images/projects/bayesian-social-media-predictive.jpg" alt="Posterior predictive distributions for actual and perceived productivity">
<span style="font-size:0.85em;color:#7a7a7a;">Posterior predictive distributions for a representative person: actual productivity, mean 4.93 (95% interval 2.77–7.03); perceived productivity, mean 5.43 (95% interval 3.21–7.88).</span>

## Limitations

- **Simulated, self-reported data:** the records mimic survey responses, so the findings describe patterns in this dataset rather than causal effects in real workers.
- **Imputation:** median imputation may understate the true variability of some behaviors.
- **Small subgroups:** some job types and the "Other" gender category are small, which widens their credible intervals. Hierarchical models or longitudinal data would be natural next steps.
