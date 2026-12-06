---
title: "Power Calculation for Cluster Randomized Trials with Binary Outcomes"
excerpt: "M.S. thesis, Department of Biostatistics, Yale School of Public Health (2023). A maximum likelihood approach to power calculation for parallel cluster randomized trials with binary outcomes under a GLMM, checked against 100,000-replicate simulations and the standard normal approximation.<br/><img src='/images/projects/crt-schematic.jpg'>"
collection: portfolio
kind: project
permalink: /projects/crt-power-thesis/
---

<a href="https://github.com/LitingKu/CRT-power-binary-GLMM" target="_blank">Code on GitHub</a> · <a href="/files/LitingKu_MS_Thesis_CRT_Power.pdf" target="_blank">Thesis (PDF)</a>

*M.S. thesis, Department of Biostatistics, Yale School of Public Health, 2023. Advisor: Dr. Xin Zhou.*

## Question

In a **cluster randomized trial (CRT)**, whole groups such as clinics, schools or villages are randomized instead of individuals. People in the same cluster tend to have similar outcomes (measured by the intraclass correlation, ICC), so a CRT needs more participants than an individually randomized trial to reach the same power.

<img src="/images/projects/crt-schematic.jpg" alt="Individual randomization versus cluster randomization">
<span style="font-size:0.85em;color:#7a7a7a;">Individual randomization (left) versus cluster randomization (right).</span>

The usual way to plan these trials inflates an individually randomized sample size by a *design effect* and relies on a **normal approximation**. Most existing methods also focus on continuous outcomes or on GEE models. My thesis asked: **for binary outcomes analyzed with a generalized linear mixed model (GLMM), how accurate is the standard power calculation, and can a likelihood-based approach do better?**

## Method

- **Model:** a parallel two-arm CRT with *I* clusters per arm and *K* people per cluster, analyzed with a logistic GLMM with a normally distributed random cluster effect.
- **Derivation:** I derived the asymptotic variance of the treatment-effect estimate from the full likelihood. The random effect is integrated out with Gauss–Hermite quadrature, and the variance comes from the inverse of the Fisher information matrix. Power then follows from the Wald test.
- **Evaluation:** I compared the maximum likelihood power with the standard normal-approximation formula and with "true" power estimated from **100,000 simulated trials** per setting. I varied the outcome prevalence, the direction of the effect, the ICC, the number of clusters and the cluster size (all in R). The R code, including a `PowerCal()` function you can use for your own trial designs, is <a href="https://github.com/LitingKu/CRT-power-binary-GLMM" target="_blank">on GitHub</a>.

## Results

<img src="/images/projects/crt-power-curves.jpg" alt="Power curves comparing simulation, maximum likelihood and normal approximation as the number of clusters per arm increases">
<span style="font-size:0.85em;color:#7a7a7a;">Power as the number of clusters per arm grows, for six designs: simulated power (red), maximum likelihood (green) and normal approximation (blue).</span>

- **When the outcome is rare (prevalence of 10% or less), the normal approximation can be clearly off.** It **overestimated** power when the intervention increased prevalence and **underestimated** it when the intervention decreased prevalence. The maximum likelihood power stayed close to the simulated power, and the agreement improved as clusters were added or made larger.
- **When the outcome is common (prevalence above about 20%),** both methods closely matched the simulations.

## Applying it to two published trials

| Trial | Design target | Normal approximation | Maximum likelihood | Simulation |
|---|---|---|---|---|
| Adolescent tobacco-use prevention (Hovell et al., 1996) | 80% | 83% | 94% | 92% |
| Exclusive breastfeeding intervention (Kimani-Murage et al., 2013) | 80% | 80% | 70% | 71% |

In the **tobacco-use trial**, the planned power was likely **underestimated**, meaning the trial may have enrolled more participants than it needed. In the **breastfeeding trial**, the planned power was likely **overestimated**: the trial had closer to a 70% chance of detecting its target effect, which raises the risk of an underpowered, "negative" trial. In both cases, the maximum likelihood method matched the simulations.

## Takeaways

For trials with rare binary outcomes, power and sample size should be checked with a method that respects the binary, clustered structure of the data. Otherwise, trials risk wasting resources or missing real effects. The work also showed that the ICC should be reported in more detail, for example separately by arm, because it can differ between the control and intervention groups for binary outcomes.
