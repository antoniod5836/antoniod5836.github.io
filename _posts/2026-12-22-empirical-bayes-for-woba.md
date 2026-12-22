---
title: Empirical Bayes for WOBA projections
permalink: /:title/
---


# Empirical Bayes for WOBA projections

Projecting a hitter's future performance is difficult because observed batting outcomes combine underlying ability with considerable variation. A player who hits four home runs in his first 50 plate appearances may be an excellent power hitter, but that short stretch is not enough to establish his true home-run rate. Another player who hits none in the same number of plate appearances should not automatically be treated as a hitter with no power.

This is a problem of **estimation under unequal sample sizes**. Players accumulate different amounts of playing time, and their observed rates are not equally reliable. A projection method should account for that uncertainty rather than treating every observed rate as equally informative.

In this analysis, I compare several approaches to projecting hitter wOBA: weighted linear regression, an empirical Bayes estimator applied to individual wOBA components, and simple benchmarks based on observed wOBA and the league average. The empirical Bayes approach is attractive because it is straightforward, uses only historical outcome counts, and explicitly adjusts the amount of shrinkage to the amount of data available for each player.

## The data: a lot of plate appearances, but uneven player samples

The analysis begins with 325,633 plate appearances and 34 available features. That is a substantial number of observations at the plate-appearance level, but the distribution of plate appearances across batters is highly right-skewed. Many players have relatively small individual samples. The same pattern appears when the data are divided into season halves and in the holdout group.

That distinction matters. A large overall dataset does not necessarily mean that every player has enough observations to estimate his individual batting rates precisely. A hitter with hundreds of plate appearances provides considerably more information about his underlying rates than a hitter with only a few dozen.

There are also some data-quality considerations:

- Four pitch-location fields do not behave like plate-appearance counts. `nInZone` and `nZSwing` are identical row by row, as are `nOutZone` and `nOSwing`; `nZWhiff` and `nOWhiff` are zero throughout. These fields encode the zone location of the final contacted pitch rather than activity across all pitches in the plate appearance.
- Exit velocity, launch angle, and spray angle are missing for plate appearances that did not end in a ball in play. This is expected given how those measurements are defined.
- The plate-appearance file contains 325,633 rows, while the season-half aggregate totals 327,430 plate appearances. The difference appears to reflect balls in play that are not represented in the plate-appearance file and is less than one percent of the aggregate total.
- The 2026 holdout includes 70 batters who do not appear in the training data. These players may be rookies or players returning from injuries or minor-league stints.

The data contain more than outcome counts. Potential predictors include age, batter and pitcher handedness, plate-discipline measures, contact quality, park, game state, pitcher characteristics, and time. Those variables could support richer prediction models. The empirical Bayes estimator considered here deliberately takes a simpler route.

## What should a hitter projection estimate?

Weighted on-base average (wOBA) combines several offensive outcomes using different weights. The analysis focuses on six components:

- Walks (BB)
- Hit by pitch (HBP)
- Singles (1B)
- Doubles (2B)
- Triples (3B)
- Home runs (HR)

Rather than estimating wOBA as one undifferentiated quantity, the empirical Bayes approach estimates each component rate separately and then combines the adjusted rates using the wOBA weights.

This component-level strategy is useful for two reasons. First, the six outcomes occur at different frequencies, so their rates have different levels of sampling variability. Second, it preserves information about *how* a player produces his offensive value. Two players can have similar projected wOBA while reaching that projection through very different combinations of walks, contact, and power.

## Three ways to approach the projection problem

### 1. Random forest

A random forest can learn nonlinear relationships and interactions between a response and a set of predictors. The initial model used plate-appearance-level information including inning and outs, batter and pitcher handedness, pitcher fastball velocity, swings, whiffs, whether the plate appearance ended in a ball in play, and the number of pitches in the plate appearance.

The model was specified with 300 trees and a minimum terminal-node size of 25. These settings were selected heuristically; a formal hyperparameter-tuning procedure was not performed.

The idea is to predict wOBA at the plate-appearance level and then average predictions by batter over the evaluation period. This makes use of the richer tracking and game-context information, but it also raises modeling questions about repeated observations from the same player and the choice of tuning parameters.

### 2. Weighted linear regression

The weighted least-squares (WLS) alternative first aggregates plate appearances to the batter level. Counting outcomes are summed, while rates and tracking measurements are calculated for each player. Examples include walk rate, strikeout rate, swing-and-miss rate, average exit velocity, average launch angle, and hard-hit rate.

The resulting player-level wOBA is regressed on these predictors. Each player is weighted by his number of plate appearances, so players with larger samples have more influence on the fitted coefficients than players whose observed rates are based on relatively little playing time.

This is a more structured model than the random forest. In the analysis, the WLS specification used a simple additive linear form, without a dedicated feature-selection procedure or explicit nonlinear terms and interactions.

### 3. Component-level empirical Bayes

The empirical Bayes (EB) estimator takes a different approach. It does not attempt to predict a player's outcome rates from a large collection of features. Instead, it starts with the player's observed outcome counts and adjusts the corresponding rates toward the population average.

The intuition is simple: an observed rate based on a small number of plate appearances is noisy. It should generally be pulled more strongly toward the league average than a rate based on a large number of plate appearances.

For example, consider two hitters with the same observed home-run rate. If one rate is based on 20 plate appearances and the other on 1,000, the second provides much stronger evidence about the player's underlying home-run ability. Empirical Bayes reflects that difference by applying more shrinkage to the first estimate and less to the second.

A player with no major-league plate appearances in the historical training data has no player-specific outcome information to contribute. Under this estimator, that player's rate is therefore the league-average rate, unless additional information—such as minor-league performance—is incorporated into the prior.

## How the empirical Bayes estimator works

For a particular outcome, let:

- \(n_i\) be batter \(i\)'s number of plate appearances;
- \(y_i\) be the number of times the outcome occurred;
- \(\widehat p_i = y_i/n_i\) be the batter's observed rate;
- \(\mu\) be the population-average rate for that outcome;
- \(M\) be the estimated prior concentration, expressed on the scale of plate appearances.

The adjusted rate is

\[
\widetilde p_i
=
\frac{y_i + M\mu}{n_i+M}
=
\frac{n_i}{n_i+M}\widehat p_i
+
\frac{M}{n_i+M}\mu.
\]

This expression makes the shrinkage explicit. The adjusted rate is a weighted average of the batter's observed rate and the population average. The batter-specific weight is \(n_i/(n_i+M)\), while the population-average weight is \(M/(n_i+M)\).

When \(n_i=M\), the two receive equal weight. When \(n_i\) is much larger than \(M\), the batter's observed rate receives most of the weight. When \(n_i\) is small relative to \(M\), the estimate is pulled more strongly toward the population average. If \(n_i=0\), the adjusted rate is \(\mu\).

### Estimating the amount of shrinkage

The analysis uses a beta-binomial model for each outcome. The underlying batter-specific rate is modeled as varying across players according to a beta distribution, and the observed count conditional on a player's rate follows a binomial distribution.

The beta-binomial distribution is fitted by maximum likelihood to the historical outcome-count and plate-appearance pairs, using the provided eligibility table. The fitted distribution supplies two quantities for each outcome:

1. The population-average rate, \(\mu\).
2. The concentration parameter, \(M\), which controls how strongly individual rates are shrunk toward the population average.

The concentration parameter is estimated separately for walks, hit by pitch, singles, doubles, triples, and home runs. Consequently, the six outcomes need not have the same stabilization point or receive the same degree of shrinkage.

After adjusting the six rates separately, the estimator combines them using the weights in the wOBA formula. Importantly, this model uses historical outcome counts and plate appearances only. It does not use the additional tracking and game-context features available in the data.

## Comparing predictive performance

The approaches were evaluated using held-out season-half outcomes. Predictive accuracy was summarized using root mean squared error (RMSE) and mean absolute error (MAE). The comparison also includes the unshrunk observed wOBA and a league-average baseline.

| Model | Fold 1 RMSE | Fold 1 MAE | Fold 2 RMSE | Fold 2 MAE | Fold 3 RMSE | Fold 3 MAE |
|:--|--:|--:|--:|--:|--:|--:|
| Component-level empirical Bayes | 0.0868 | 0.0571 | 0.0852 | 0.0544 | 0.0876 | 0.0539 |
| Weighted linear regression | 0.1040 | 0.0648 | 0.0922 | 0.0607 | 0.1010 | 0.0609 |
| Unshrunk raw wOBA | 0.1170 | 0.0730 | 0.0985 | 0.0616 | 0.1020 | 0.0609 |
| League-average baseline | 0.0886 | 0.0595 | 0.0884 | 0.0594 | 0.0915 | 0.0610 |

The empirical Bayes estimator has the lowest RMSE and MAE in each of the three reported folds. It improves on both the unshrunk player-level rate and the league-average baseline. The WLS model also improves on the unshrunk rate, but does not match the empirical Bayes results in these folds.

These results illustrate the value of accounting for sample size when estimating player rates. The unshrunk estimate can be highly variable for players with limited playing time, while the league-average baseline discards all player-specific information. Empirical Bayes provides a compromise: it retains individual evidence while adjusting for how much evidence is available.

The original analysis also explored a random forest model. However, the performance table above does not report random-forest metrics, so no numerical comparison with that model is included here.

## A player comparison: Giancarlo Stanton and José Ramírez

One benefit of estimating the six outcome rates separately is that the resulting projections can be decomposed into their offensive components. Two players can arrive at similar projected wOBA through very different profiles.

The analysis reports projected wOBA values of .344 for Giancarlo Stanton and .343 for José Ramírez.

| wOBA component contribution | Giancarlo Stanton | José Ramírez |
|:--|--:|--:|
| Walks | .063 | .058 |
| Hit by pitch | .005 | .006 |
| Singles | .108 | .124 |
| Doubles | .052 | .058 |
| Triples | .003 | .005 |
| Home runs | .120 | .093 |
| **Projected wOBA** | **.344** | **.343** |

Stanton's projection is driven more heavily by home runs. The reported home-run contribution is .120, compared with .093 for Ramírez. Ramírez makes up much of that difference through singles and doubles, with smaller contributions from triples and hit by pitch.

One numerical detail should be checked against the original calculation before publication: the six rounded component contributions shown above sum to .351 for Stanton and .349 for Ramírez, whereas the report gives projected wOBA values of .344 and .343. I have preserved the figures as reported rather than silently changing either set of numbers.

The players' underlying contact and plate-discipline profiles help illustrate the contrast:

| Metric | Giancarlo Stanton | José Ramírez |
|:--|--:|--:|
| Plate appearances | 659 | 1,211 |
| Average exit velocity (mph) | 95.1 | 89.4 |
| Hard-hit rate | 56.7% | 39.0% |
| Strikeout rate | 32.3% | 11.8% |
| Walk rate | 9.4% | 8.4% |
| Whiff rate | 35.0% | 15.0% |

Stanton's average exit velocity is substantially higher, and his hard-hit rate is nearly 18 percentage points higher. At the same time, his strikeout and whiff rates are also much higher. Ramírez makes contact more often, while Stanton produces substantially more impact when he does make contact.

This is precisely the kind of distinction that a single projected wOBA cannot communicate. The component-level estimates show that two players with nearly identical projected offensive value can have very different paths to producing it. That information could be useful for more detailed player evaluation and for downstream decisions such as roster or lineup construction.

## What the shrinkage thresholds tell us about the holdout group

The estimated concentration parameter \(M\) can also be interpreted as a stabilization point: it is the number of plate appearances at which the player's observed rate and the population average receive equal weight.

The analysis compared these outcome-specific thresholds with the 2026 first-half holdout population:

| Outcome | Stabilization point (PA) | Holdout batters below the threshold |
|:--|--:|--:|
| Walks | 124 | 28.5% |
| Home runs | 204 | 35.9% |
| Singles | 246 | 38.0% |
| Hit by pitch | 273 | 40.2% |
| Triples | 521 | 55.5% |
| Doubles | 1,671 | 100.0% |

The thresholds vary substantially across outcomes. Every batter in the holdout group is below the estimated stabilization point for doubles. More than half are below the threshold for triples as well.

This reinforces why the amount of playing time matters. Even players with a meaningful number of plate appearances may not have enough observations to estimate the rarer components precisely. Shrinkage is not simply a device for inexperienced players; it can matter for established hitters too, depending on the outcome being estimated.

## Limitations

The empirical Bayes estimator is intentionally simple, but that simplicity comes with limitations.

**No information for players without historical major-league data.** The 70 holdout batters absent from the 2024–2025 training data all receive the same league-average projection. Incorporating minor-league or prospect information could make those projections more informative.

**No aging or recency adjustment.** All historical plate appearances receive equal weight. This may be particularly consequential when comparing players at different career stages, including the Stanton and Ramírez examples.

**Tracking information is not used in the final estimator.** The empirical Bayes model cannot distinguish a player experiencing poor results despite strong contact quality from one whose underlying contact quality has declined. Park factors, handedness splits, and pitcher quality are also omitted.

**The six outcome rates are modeled independently.** The components could instead be represented jointly as a multinomial outcome. A joint model could account for their shared structure and potentially improve estimation.

The alternative WLS and random forest models have limitations of their own. The WLS specification uses a simple additive functional form, without a dedicated feature-selection procedure or explicit nonlinearities and interactions. The random forest was not tuned through cross-validation, and its initial specification did not explicitly account for the repeated-measures structure of plate appearances within players.

## Where to go next

There are several natural extensions.

1. **Use player-specific prior means.** Instead of shrinking every batter toward the same league-average rate, the prior mean could depend on contact quality, such as exit velocity and launch angle. The shrinkage structure would remain similar, but the target of shrinkage would become player-specific.
2. **Improve feature selection and functional form.** A variable-selection method such as LASSO could help identify useful WLS predictors. Nonlinear terms and interactions could also be considered.
3. **Fit a Bayesian hierarchical model.** A hierarchical model could represent the repeated-measures structure, model the six outcomes jointly, and produce posterior intervals rather than point projections alone. It would also provide a principled way to partially pool information across players.
4. **Revisit flexible machine learning methods with more data.** A longer training window would support more careful hyperparameter tuning. Methods designed for clustered or repeated-measures data, as well as ensemble approaches such as Super Learner, could be explored.

## Conclusion

Projecting hitter performance requires balancing individual results against the uncertainty created by limited playing time. Raw player rates can be too noisy, while a league-average estimate ignores meaningful differences between hitters.

The component-level empirical Bayes estimator offers a practical middle ground. It shrinks each outcome rate toward its historical population average, with the amount of shrinkage determined by an estimated beta-binomial distribution. In the three reported validation folds, it outperforms the unshrunk rate, the league-average baseline, and the weighted linear regression model on both RMSE and MAE.

Just as importantly, estimating the components separately makes the projections easier to interpret. Stanton and Ramírez have nearly identical projected wOBA values, but their offensive contributions look quite different. A useful projection should do more than produce a number: it should help explain the player profile behind that number.
