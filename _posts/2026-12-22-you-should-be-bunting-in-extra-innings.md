---
title: You should be bunting in extra innings
permalink: /:title/
---


# You should be bunting in extra innings

## Introduction

Baseball has undergone a fundamental transformation over the past two decades. The rise of advanced analytics, commonly referred to as sabermetrics, has changed how teams evaluate players, construct lineups, and make strategic decisions.

One of the most notable consequences has been the decline of the sacrifice bunt. For decades, bunting was considered an important component of so-called *small-ball*: an offensive strategy built around putting runners in scoring position, advancing them through aggressive base running, and manufacturing runs without relying exclusively on extra-base hits.
However, modern statistical analysis challenged the effectiveness of this approach. An out is a valuable resource, and sacrificing one to advance a runner does not always generate enough additional run production to justify the cost. As a result bunting has become increasingly uncommon in modern Major League Baseball (MLB).

But what happens when the rules of the game change? In 2020, MLB introduced a rule placing a runner on second base at the beginning of every extra inning. Often called the *ghost runner*, this rule was designed to increase offensive production and shorten games. This seemingly small change creates an interesting strategic question: Does bunting become a more effective strategy when a team begins an extra inning with a runner already in scoring position? In this article I use causal inference and machine learning methods to investigate whether bunting during the first plate appearance of an extra inning increases the home team's probability of winning.


## Ghost runner 

Under the current extra-inning rules each team begins its half-inning with a runner on second base. Consider a situation in which the away team fails to score in the top half of an extra inning. The game remains tied, and the home team comes to bat with a runner already on second. The home team now has an opportunity to win the game without necessarily recording a hit.

One possible strategy is to sacrifice the first out by bunting, advancing the runner to third base. With a runner on third and fewer than two outs, the home team has several opportunities to score a run and end the game. The logic behind this strategy is straightforward: advancing a runner from second to third may increase the probability of scoring, particularly when a single run is sufficient to win.

However, intuition alone is not enough to establish that bunting is effective. The relevant question is not simply whether teams that bunt tend to win more often. It is whether those same teams would have been less likely to win had they chosen to swing away instead. That distinction is fundamental to causal inference.

## Turning a baseball question into a causal inference problem

A straightforward comparison between teams that bunt and teams that swing can be misleading. For example, teams do not randomly decide whether to bunt. The decision may depend on the batter's characteristics, the opposing pitcher, the defensive alignment, and other circumstances surrounding the game. These factors may also influence the probability of winning. Consequently, a higher winning percentage among teams that bunt does not necessarily mean that bunting caused the improvement.

To address this problem, I frame the analysis as an observational causal inference study. The unit of analysis is a plate appearance, specifically the first plate appearance by the home team in an extra inning when the game remains tied following the away team's half-inning. The treatment is whether the batter bunts a ball into play or swings away. The outcome indicates whether the home team wins during that half-inning.

The quantity of interest is the **average treatment effect (ATE)**: The difference between the probability of winning if the home team were to bunt and the probability of winning if the home team were to swing away. Of course, we can only observe what actually happened. We cannot simultaneously observe both possible outcomes for the same plate appearance. This is the fundamental problem of causal inference, and it motivates the statistical methods used in the analysis.

<details markdown="1">
<summary>Show R Code</summary>

```r
library(tidyverse)
library(baseballr)
library(Lahman)
library(WeightIt)
library(survey)
library(SuperLearner)


source("C:/Users/Antonio/Desktop/SportsRes/MLBbookR/defensive.R")

eif_ate <- function(dat, mu1, mu0, probA1) {
  A <- dat$A
  Y <- dat$Y
  pihat <- pmin(pmax(probA1, 1e-6), 1 - 1e-6)
  n <- nrow(dat)

  phi1 <- A * (Y - mu1) / pihat + mu1
  phi0 <- (1 - A) * (Y - mu0) / (1 - pihat) + mu0
  diff_phi <- phi1 - phi0

  est <- mean(diff_phi)
  se <- sd(diff_phi) / sqrt(n)

  rr_est <- mean(phi1) / mean(phi0)
  v1 <- var(phi1)
  v0 <- var(phi0)
  cov10 <- cov(phi1, phi0)
  rr_se <- sqrt((v1 / mean(phi0)^2 +
    (mean(phi1)^2 / mean(phi0)^4) * v0 -
    (2 * mean(phi1) / mean(phi0)^3) * cov10) / n)

  list(
    ate_est = est,
    ate_se = se,
    ate_ci = est + c(-1, 1) * 1.96 * se,
    rr_est = rr_est,
    rr_ci = exp(log(rr_est) + c(-1, 1) * 1.96 * (rr_se / rr_est))
  )
}

years <- 2020:2025
year_chr <- as.character(years)

retro_data <- baseballr::retrosheet_data(
  here::here("C:/Users/Antonio/Desktop/SportsRes/MLBbookR/retro"),
  years
)

events_by_year <- retro_data[year_chr] %>%
  map("events") %>%
  set_names(year_chr)

ident <- People %>% distinct(playerID, retroID)

batting_stats <- battingStats(
  data = Lahman::Batting,
  idvars = c("playerID", "yearID", "stint", "teamID", "lgID"),
  cbind = TRUE
)

bats_by_year <- batting_stats %>%
  filter(yearID %in% years) %>%
  left_join(ident, by = "playerID") %>%
  filter(!is.na(retroID)) %>%
  summarise(OPS = mean(replace_na(OPS, 0)), .by = c(yearID, retroID)) %>%
  rename(bat_id = retroID) %>%
  split(.$yearID)

pitch_by_year <- Pitching %>%
  filter(yearID %in% years) %>%
  left_join(ident, by = "playerID") %>%
  filter(!is.na(retroID)) %>%
  summarise(
    ERA = mean(replace_na(ERA, 0)),
    BAOpp = mean(replace_na(BAOpp, 0)),
    BFP = sum(replace_na(BFP, 0)),
    .by = c(yearID, retroID)
  ) %>%
  rename(pit_id = retroID) %>%
  split(.$yearID)

def_names <- paste0("def_", 20:25)
has_defs <- all(vapply(def_names, exists, logical(1), envir = .GlobalEnv))
if (has_defs) {
  def_by_year <- set_names(mget(def_names, envir = .GlobalEnv), year_chr)
}

retro_all <- imap_dfr(events_by_year, function(ev, yr) {
  out <- ev %>%
    mutate(brate = mean(bunt_fl, na.rm = TRUE) * 100, .by = bat_id) %>%
    left_join(bats_by_year[[yr]] %>% select(-yearID), by = "bat_id") %>%
    left_join(pitch_by_year[[yr]] %>% select(-yearID), by = "pit_id")

  if (has_defs) {
    out <- left_join(out, def_by_year[[yr]], by = "away_team_id")
  }
  out
})

# First and last home PA in tied extra innings
extra_tied <- retro_all %>%
  filter(inn_ct > 9, bat_home_id == 1, away_score_ct == home_score_ct) %>%
  group_by(game_id, inn_ct)

fp <- slice_head(extra_tied, n = 1) %>% ungroup()
last_pa <- slice_tail(extra_tied, n = 1) %>% ungroup()

covars <- c("OPS", "ERA", "BAOpp", "BFP", "brate", "First", "Third", "TotalRS")
available_covars <- intersect(covars, names(last_pa))

model_df <- last_pa %>%
  mutate(
    A = as.numeric(fp$bunt_fl),
    Y = as.numeric(game_end_fl)
  ) %>%
  select(all_of(c("A", "Y", available_covars))) %>%
  mutate(across(where(is.numeric), ~ replace_na(.x, mean(.x, na.rm = TRUE))))
```

</details>


## Estimation

To estimate the causal effect of bunting, I use several approaches that account for differences between plate appearances in which a bunt is attempted and those in which the batter swings away.

These methods include:

- **Inverse probability weighting (IPW):** Uses the estimated probability of bunting to reweight observations, attempting to create a more comparable population of plate appearances.
- **Augmented inverse probability weighting (AIPW):** Combines propensity score weighting with an outcome regression model. Its doubly robust property allows consistent estimation when either the treatment or outcome model is correctly specified, under the relevant regularity conditions.
- **Riesz regression:** Uses a regression-based approach to estimate the weighting function associated with the causal parameter.
- **Calibrated debiased machine learning (CDML):** Incorporates machine learning and calibration techniques to address challenges associated with practical positivity violations.

The motivation for using multiple estimators is that observational data can present substantial modeling challenges. In particular, some combinations of player characteristics and game circumstances may make bunting extremely unlikely. These situations can create practical positivity problems, potentially destabilizing conventional inverse probability weighting estimators. Using several approaches allows us to examine whether the estimated effect is consistent across different estimation strategies.



<details markdown="1">
<summary>Show R Code</summary>

```r
# SuperLearner nuisance models
sl_lib <- c("SL.glm", "SL.gam", "SL.mean", "SL.ranger")
x_covs <- model_df[, available_covars, drop = FALSE]

set.seed(86)
a_fit <- SuperLearner(
  Y = model_df$A,
  X = x_covs,
  family = binomial(),
  SL.library = sl_lib,
  method = "method.NNLS"
)

y_fit <- SuperLearner(
  Y = model_df$Y,
  X = cbind(A = model_df$A, x_covs),
  family = binomial(),
  SL.library = sl_lib,
  method = "method.NNLS"
)

pihat <- as.numeric(predict(a_fit, newdata = x_covs)$pred)
y1hat <- as.numeric(predict(y_fit, newdata = cbind(A = 1, x_covs))$pred)
y0hat <- as.numeric(predict(y_fit, newdata = cbind(A = 0, x_covs))$pred)

aipw_res <- eif_ate(model_df, mu1 = y1hat, mu0 = y0hat, probA1 = pihat)

# IPW (weighted GLM)
weighted_data <- weightit(
  reformulate(available_covars, response = "A"),
  data = model_df,
  method = "glm",
  estimand = "ATE"
)
model_df$weights <- weighted_data$weights

design_obj <- svydesign(ids = ~1, weights = ~weights, data = model_df)

weighted_model <- svyglm(Y ~ A, design = design_obj, family = gaussian())
ipw_rd <- as.numeric(coef(weighted_model)["A"])
ipw_rd_ci <- as.numeric(confint(weighted_model, "A"))


# Naive ATE & 95% CI
y1 <- model_df$Y[model_df$A == 1]
y0 <- model_df$Y[model_df$A == 0]
naive_est <- mean(y1) - mean(y0)
naive_se <- sqrt(var(y1) / length(y1) + var(y0) / length(y0))
naive_ci <- naive_est + c(-1, 1) * 1.96 * naive_se

list(
  aipw = aipw_res,
  ipw_rd = ipw_rd,
  ipw_rd_ci = ipw_rd_ci,
  naive_ate = naive_est,
  naive_ci = naive_ci
)
```
</details>

## What does the analysis suggest?

The analysis uses MLB plate appearance data from the 2020–2025 seasons.

We identified 958 situations in which the away team failed to score in the top half of an extra inning while the game remained tied, leaving the home team with the opportunity to bat with a runner on second base.

The estimated average treatment effects were positive across all five approaches.

| Method | ATE | SE | 95% CI |
| :--- | :---: | :---: | :---: |
| Augmented inverse probability weighting (AIPW) | 0.13 | 0.03 | (0.06, 0.20) |
| Calibrated debiased machine learning (CDML) | 0.12 | 0.02 | (0.08, 0.15) |
| Riesz regression | 0.14 | 0.03 | (0.09, 0.19) |
| Inverse probability weighting (IPW) | 0.14 | 0.04 | (0.06, 0.23) |
| Naive sample means | 0.14 | 0.06 | (0.02, 0.27) |

*Estimates by method with corresponding standard errors and 95% confidence intervals.*


The results are particularly interesting because the estimated effects are relatively consistent across the different methods.

The AIPW estimate suggests that bunting increases the home team's probability of winning by approximately **13 percentage points** compared with swinging away.

The CDML estimate is similar, at approximately 12 percentage points.

Furthermore, the machine learning-based approaches produce smaller standard errors than the naive comparison, suggesting that accounting for differences between plate appearances can improve statistical precision.

Taken together, these findings suggest that bunting may be a considerably more effective strategy in extra innings under the current MLB rules than traditional evaluations of the sacrifice bunt would suggest.

## Can we trust the results?

There is an important distinction between identifying an association and identifying a causal effect. Because this analysis uses observational data, it relies on assumptions that cannot be verified directly from the observed data. One particularly important assumption is **no unmeasured confounding**. In practical terms, this means that after accounting for the measured characteristics included in the analysis, there are no additional unobserved factors that simultaneously influence the decision to bunt and the probability of winning. This is a strong assumption in baseball. For example, managerial strategy, player-specific bunting ability, and other contextual factors could influence both treatment assignment and the outcome.  The results should therefore be interpreted in the context of the assumptions required for causal identification rather than as definitive proof that bunting will improve every team's chances of winning.

## Times change 

For years baseball analytics has emphasized the importance of avoiding outs and maximizing run production. This has contributed to the decline of traditional small-ball strategies, including the sacrifice bunt. However, baseball strategy does not exist independently of the rules governing the game.

The introduction of the ghost runner fundamentally changes the circumstances under which a sacrifice bunt is attempted. With a runner already in scoring position and only one run potentially needed to win, advancing that runner may be considerably more valuable than it would be in other game situations. The findings from this analysis suggest that bunting during the first plate appearance of an extra inning can increase the home team's probability of winning.


