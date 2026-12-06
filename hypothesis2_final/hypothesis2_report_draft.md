## Hypothesis 2: Did lap times at Monza change after the 2014 hybrid-engine switch?

### Research question

In 2014 Formula 1 replaced the 2.4 L V8 engines with 1.6 L turbo-hybrid V6 power units. We ask whether the average lap time at one circuit with an unchanged layout, Monza, differs between the last four V8 seasons (2010–2013) and the first six hybrid seasons (2014–2019).

### Data

From the Kaggle *Formula 1 World Championship (1950–2026)* tables `races`, `circuits`, `lap_times` and `pit_stops` we take every Monza race from 2010 to 2019. The observation is **one value per driver per race: the driver's fastest lap** in seconds. Before taking the minimum we remove lap 1 (standing start) and each driver's pit-in and pit-out laps. We keep only drivers who completed at least 90% of the race distance (the F1 classification rule), because a driver who retired early never ran on a light fuel load, and their "fastest" lap reflects the retirement rather than the car. The fastest lap is used instead of the average lap because the dataset has no safety-car or weather flags, and the fastest lap is the measure least affected by them. 2009 is excluded because refuelling was still allowed.

This gives n = 76 values before (2010–2013) and m = 107 after (2014–2019).

| Group | n | Mean (s) | SD (s) |
|---|---|---|---|
| 2010–2013 | 76 | 87.44 | 1.74 |
| 2014–2019 | 107 | 86.30 | 2.31 |
| 2014–2016 (check) | 55 | 88.15 | 1.42 |

![Figure H2.1. (a) Fastest lap of each classified driver at Monza, by season; bars are race means. (b) Box plots of the two groups.](fig/h2_fig1_eda.png)

### Statistical formulation

Let X₁,…,Xₙ be the before-values and Y₁,…,Yₘ the after-values, with means μ_before and μ_after. We test

H₀: μ_before = μ_after  versus  H₁: μ_before ≠ μ_after,  at α = 0.05.

The alternative is two-sided because we had no reliable prior expectation of the direction: the hybrid cars were heavier, but engine and aerodynamic development continued.

### Method and assumptions

1. **Equality of variances: F-test.** Under normality and independence, F = S₁²/S₂² ~ F(n−1, m−1) when σ₁² = σ₂². We use the two-sided version because we only need to know whether the variances are equal. This decides which t-test to use.
2. **Difference of means.** If the F-test does not reject equal variances, we use the **pooled two-sample t-test**: S_p² = ((n−1)S₁² + (m−1)S₂²)/(n+m−2) and T = (Ȳ − X̄) / (S_p √(1/n + 1/m)) ~ t(n+m−2) under H₀. The pooled test needs equal variances, because the common σ² must cancel. If the F-test rejects equal variances, we use the **z-test for the difference of means**, Z = (Ȳ − X̄) / √(σ₁²/n + σ₂²/m) ~ N(0,1), with the unknown variances replaced by S₁² and S₂². This replacement is justified for large samples (here n = 76, m = 107), and the test does not assume equal variances. The 95% confidence interval for μ_after − μ_before is (Ȳ − X̄) ± q · SE, where q is the t or normal quantile. It is equivalent to the test: we reject H₀ exactly when the interval does not contain 0.
3. **Normality.** Q-Q plots, Shapiro–Wilk and the Kolmogorov–Smirnov test with estimated parameters (Lilliefors correction). Shapiro–Wilk rejects normality in both groups (p = 0.043 before, p = 0.016 after) and Lilliefors rejects it for the after-group (p = 0.048). The Q-Q plots show mild departures in the tails, and the after-group is bimodal (Figure H2.1a: 2014–2016 vs 2017–2019). With n = 76 and m = 107, the central limit theorem makes X̄ and Ȳ approximately normal regardless, so the test for the means remains approximately valid. The F-test is more sensitive to non-normality, so we treat its result as a guide rather than as proof.
4. **Independence.** The two groups come from different seasons, so independence between them is reasonable. Within a group it is **not**: drivers in the same race share weather, track surface and tyres, and Figure H2.1a shows the values clustering by race. To check how much this matters we repeat the test with one value per race (the race mean), which gives independent observations but only 4 and 6 of them.

### Results

The F-test gives f = 3.013 / 5.358 = 0.562, p = 0.009, so we reject equal variances and use the large-sample z-test for the main comparison. For the robustness checks the F-test does not reject (p = 0.12, 0.48, 0.91), so they use the pooled t-test.

| Comparison | Test | Mean difference (after − before), s | 95% CI | Statistic | p |
|---|---|---|---|---|---|
| **A. Main: drivers, 2014–2019** | **z** | **−1.14** | **[−1.73, −0.56]** | **z = −3.82** | **0.0001** |
| B. Drivers, 2014–2016 only | pooled t, df 129 | +0.71 | [0.15, 1.27] | t = 2.49 | 0.014 |
| C. Race means, 2014–2019 | pooled t, df 8 | −1.24 | [−4.23, 1.75] | t = −0.96 | 0.37 |
| D. Race means, 2014–2016 only | pooled t, df 5 | +0.66 | [−2.02, 3.33] | t = 0.63 | 0.55 |

For comparison, the pooled t-test on A gives the same conclusion (t = −3.64, df = 181, p = 0.0004).

![Figure H2.2. 95% confidence intervals for μ_after − μ_before. Orange: significant at 5%; grey: not significant.](fig/h2_fig2_ci.png)

### Conclusion

In the main test (A) we reject H₀ at the 5% level (p = 0.0001): the mean fastest lap at Monza in 2014–2019 was about 1.1 s **shorter** than in 2010–2013 (95% CI 0.56 to 1.73 s).

The checks show that this result should not be read as "hybrid engines made cars faster". When we restrict the after-period to 2014–2016 (B), the sign reverses: the early hybrid cars were about 0.7 s **slower** (p = 0.014). The faster average in 2014–2019 comes from the 2017–2019 seasons, after a separate rule change made the cars wider with more downforce (a fact from outside the dataset). When we use one value per race (C, D), neither difference is significant, because race-to-race variation (1–3 s) is large compared to the difference and there are only ten races.

### Limitations

- **Dependence within races.** The driver-level tests treat 183 values as independent, but values in the same race are correlated. Their p-values are therefore too small. The race-level tests are valid but have very low power.
- **Confounding.** "After 2014" also includes new tyres, the 2017 aerodynamic change and ongoing car development, so the test cannot isolate the engine effect.
- **Normality** holds only approximately; we rely on the sample sizes (central limit theorem).
- **Missing context variables.** The dataset has no weather or safety-car information, so we used the fastest lap as the most robust measure instead of controlling for these factors.
