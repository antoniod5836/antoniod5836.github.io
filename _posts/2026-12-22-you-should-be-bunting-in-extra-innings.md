
# You should probably be bunting in extra innings.

## Introduction

Baseball has undergone a fundamental transformation over the past two decades. The rise of advanced analytics, commonly referred to as sabermetrics, has changed how teams evaluate players, construct lineups, and make strategic decisions.

One of the most notable consequences has been the decline of the sacrifice bunt. For decades, bunting was considered an important component of so-called *small-ball*: an offensive strategy built around putting runners in scoring position, advancing them through aggressive base running, and manufacturing runs without relying exclusively on extra-base hits.
However, modern statistical analysis challenged the effectiveness of this approach. An out is a valuable resource, and sacrificing one to advance a runner does not always generate enough additional run production to justify the cost.As a result, bunting has become increasingly uncommon in modern Major League Baseball (MLB).

But what happens when the rules of the game change? In 2020, MLB introduced a rule placing a runner on second base at the beginning of every extra inning. Often called the *ghost runner*, this rule was designed to increase offensive production and shorten games. This seemingly small change creates an interesting strategic question: **Does bunting become a more effective strategy when a team begins an extra inning with a runner already in scoring position?** In this article, I use causal inference and machine learning methods to investigate whether bunting during the first plate appearance of an extra inning increases the home team's probability of winning.

## The ghost runner changes the equation

Under the current extra-inning rules, each team begins its half-inning with a runner on second base. Consider a situation in which the away team fails to score in the top half of an extra inning. The game remains tied, and the home team comes to bat with a runner already on second. The home team now has an opportunity to win the game without necessarily recording a hit.
One possible strategy is to sacrifice the first out by bunting, advancing the runner to third base. With a runner on third and fewer than two outs, the home team has several opportunities to score a run and end the game. The logic behind this strategy is straightforward: advancing a runner from second to third may increase the probability of scoring, particularly when a single run is sufficient to win.

However, intuition alone is not enough to establish that bunting is effective. The relevant question is not simply whether teams that bunt tend to win more often. It is whether those same teams would have been less likely to win had they chosen to swing away instead. That distinction is fundamental to causal inference.

## Turning a baseball question into a causal inference problem

A straightforward comparison between teams that bunt and teams that swing can be misleading. For example, teams do not randomly decide whether to bunt. The decision may depend on the batter's characteristics, the opposing pitcher, the defensive alignment, and other circumstances surrounding the game. These factors may also influence the probability of winning. Consequently, a higher winning percentage among teams that bunt does not necessarily mean that bunting caused the improvement.

To address this problem, I frame the analysis as an observational causal inference study. The unit of analysis is a plate appearance, specifically the first plate appearance by the home team in an extra inning when the game remains tied following the away team's half-inning. The treatment is whether the batter bunts a ball into play or swings away. The outcome indicates whether the home team wins during that half-inning.

The quantity of interest is the **average treatment effect (ATE)**: The difference between the probability of winning if the home team were to bunt and the probability of winning if the home team were to swing away. Of course, we can only observe what actually happened. We cannot simultaneously observe both possible outcomes for the same plate appearance. This is the fundamental problem of causal inference, and it motivates the statistical methods used in the analysis.

## Why machine learning can help

To estimate the causal effect of bunting, I use several approaches that account for differences between plate appearances in which a bunt is attempted and those in which the batter swings away.

These methods include:

- **Inverse probability weighting (IPW):** Uses the estimated probability of bunting to reweight observations, attempting to create a more comparable population of plate appearances.
- **Augmented inverse probability weighting (AIPW):** Combines propensity score weighting with an outcome regression model. Its doubly robust property allows consistent estimation when either the treatment or outcome model is correctly specified, under the relevant regularity conditions.
- **Riesz regression:** Uses a regression-based approach to estimate the weighting function associated with the causal parameter.
- **Calibrated debiased machine learning (CDML):** Incorporates machine learning and calibration techniques to address challenges associated with practical positivity violations.

The motivation for using multiple estimators is that observational data can present substantial modeling challenges.

In particular, some combinations of player characteristics and game circumstances may make bunting extremely unlikely. These situations can create practical positivity problems, potentially destabilizing conventional inverse probability weighting estimators. Using several approaches allows us to examine whether the estimated effect is consistent across different estimation strategies.

## What does the analysis suggest?

The analysis uses MLB plate appearance data from the 2020–2025 seasons.

We identified 958 situations in which the away team failed to score in the top half of an extra inning while the game remained tied, leaving the home team with the opportunity to bat with a runner on second base.

The estimated average treatment effects were positive across all five approaches.

| Method | $\widehat{\text{ATE}}$ | SE | 95% CI |
| :--- | :---: | :---: | :---: |
| Augmented inverse probability weighting (AIPW) | 0.13 | 0.03 | (0.06, 0.20) |
| Calibrated debiased machine learning (CDML) | 0.12 | 0.02 | (0.08, 0.15) |
| Riesz regression | 0.14 | 0.03 | (0.09, 0.19) |
| Inverse probability weighting (IPW) | 0.14 | 0.04 | (0.06, 0.23) |
| Naive sample means | 0.14 | 0.06 | (0.02, 0.27) |

*Estimates by method with corresponding standard errors and 95% confidence intervals.*


{% comment %}
![ate](/images/buntingATE.jpg)
{% endcomment %}

The results are particularly interesting because the estimated effects are relatively consistent across the different methods.

The AIPW estimate suggests that bunting increases the home team's probability of winning by approximately **13 percentage points** compared with swinging away.

The CDML estimate is similar, at approximately 12 percentage points.

Furthermore, the machine learning-based approaches produce smaller standard errors than the naive comparison, suggesting that accounting for differences between plate appearances can improve statistical precision.

Taken together, these findings suggest that bunting may be a considerably more effective strategy in extra innings under the current MLB rules than traditional evaluations of the sacrifice bunt would suggest.

## Can we trust the results?

There is an important distinction between identifying an association and identifying a causal effect. Because this analysis uses observational data, it relies on assumptions that cannot be verified directly from the observed data. One particularly important assumption is **no unmeasured confounding**. In practical terms, this means that after accounting for the measured characteristics included in the analysis, there are no additional unobserved factors that simultaneously influence the decision to bunt and the probability of winning. This is a strong assumption in baseball.

For example, managerial strategy, player-specific bunting ability, and other contextual factors could influence both treatment assignment and the outcome. To investigate the potential impact of this problem, the analysis also incorporates a sensitivity analysis based on causal effect bounds and the E-value. These techniques provide a framework for examining how violations of the causal assumptions could influence the estimated effect. The results should therefore be interpreted in the context of the assumptions required for causal identification rather than as definitive proof that bunting will improve every team's chances of winning.

## Conclusion: Is small-ball making a comeback?

For years, baseball analytics has emphasized the importance of avoiding outs and maximizing run production. This has contributed to the decline of traditional small-ball strategies, including the sacrifice bunt. However, baseball strategy does not exist independently of the rules governing the game.

The introduction of the ghost runner fundamentally changes the circumstances under which a sacrifice bunt is attempted. With a runner already in scoring position and only one run potentially needed to win, advancing that runner may be considerably more valuable than it would be in other game situations. The findings from this analysis suggest that bunting during the first plate appearance of an extra inning can increase the home team's probability of winning.

More broadly, this example illustrates an important principle: **a strategy that is statistically inefficient under one set of rules may become valuable when the underlying conditions change.**
Modern baseball analytics should not simply determine which strategies have historically worked. It should continually reassess those strategies as the game evolves.
