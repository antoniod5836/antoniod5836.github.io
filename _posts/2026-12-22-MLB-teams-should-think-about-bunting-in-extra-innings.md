---
title: MLB teams should think about bunting in extra innings
permalink: /:title/
---


# MLB teams should think about bunting in extra innings

## Introduction

In response to the COVID-19 pandemic Major League Baseball (MLB) instituted a series of sweeping rule changes to improve player safety, increase offensive production and decrease game time. Among the new rules was the introduction of the so-called ghost runner. Under the new rule set when a game goes to extra innings, instead of play continuing as normal, which ever team is at-bat now begins their half-inning with a runner already on second base, the ghost runner. The rationale behind this change is simple, by leading off with a runner already on second base there is a greater chance the team currently batting drives in a run, leading to a score change and a decisive result i.e. greater potential for offensive production and a shortened game time. On top of speeding up games which go to extra innings, we contend that the addition of the ghost runner also represents a new opportunity to employ the bunt. 

![MLB Bunt Balls in Play by Year](/images/bunt-attempts-by-year.png)

The bunt is a batted ball not swung at, but intentionally met with the bat and tapped slowly into the infield. When the bunt is executed effectively, the defense does not usually have time to react to both the player who put the ball in play and runners already on base now advancing. Typically, the player executing the bunt is thrown out at first base (a sacrifice), while the runners who were on base previously advance. Up to the early 2000's, the bunt was frequently employed and believed  to be a valuable tool by teams playing ``small-ball''. So called small-ball is an offensive strategy in which the batting team emphasizes placing runners on base and then advancing them to score runs without extra base hits. Individual player speed, aggressive base running and sacrifices, feature heavily while superior pitching is considered a prerequisite since games tend to be low scoring when the small-ball strategy is employed.    

With the advent of so-called sabermetrics and its later evolution into what is now called ``advanced analytics'', small-ball strategies have come under increased scrutiny and bunting specifically has been on a steady decline. Various statistical analysis have determined that bunting is largely ineffective , outs are seen as a limited resource and expending one of them to advance runners has historically, not yielded enough run production to justify the cost. Although conclusions regarding the value of particular tactics like the bunt were statistically justifiable under the previous iteration of MLB rules, such conclusions may no longer be entirely accurate. 

Using plate appearance data from the 2020-2025 major league baseball seasons we investigate cases where the home team bats after the away team fails to score in the top half of an extra inning when the game is still tied. Intuition suggests that with a runner already on second base thanks to the update rules, bunting on the first plate appearance to advance the runner to third, could increase the chances of the home team scoring and winning the game. Using the framework of causal inference we investigate this hypothesis further, and combined with new estimation techniques quantify our findings. Our analysis suggests that when the home team bunts on the first plate appear in extra innings their probability of winning the game increases to over 60\%.

## Turning a baseball question into a causal inference problem

Simply comparing the winning percentages between teams that choose to sacrifice bunt with teams that do not can be misleading. It is reasonable to believe that teams do not decide to bunt at random particularly in high leverage situations like the one we are considering here. The decision may depend on many factors like the hitting skill of the batter currently at the plate, skill of the opposing pitcher, defensive capacity of the opposing infield etc. These same factors likely also influence the probability of winning the game. So it is fair to say that a higher winning percentage among teams that bunt does not necessarily mean that bunting caused the improvement in winning chances.

To address this problem, we frame our analysis as an observational study. The unit of analysis (each row in our data set) is a plate appearance, specifically the first plate appearance by the home team in an extra inning when the game remains tied following the away team's half-inning. The "intervention" or treatment is whether the batter bunts a ball into play or swings away. The outcome indicates whether the home team wins during that half-inning. In addition we include additional variables which attempt to capture batter and pitcher skill, as well as opposing team defense. 

The quantity of interest, what we want to estimate, is the average treatment effect or ATE. In our case this is the difference between the probability of winning if the home team were to bunt and the probability of winning if the home team were to swing away. We can only observe what actually happened. We cannot simultaneously observe both possible outcomes for the same plate appearance. This is the fundamental problem of causal inference, and it motivates the statistical methods used in the analysis. First, lets get started by getting the data together. We can do this with the following R code. 

<details markdown="1">
<summary>Show R Code</summary>

```r
library(tidyverse)
library(baseballr)
library(Lahman)
library(WeightIt)
library(survey)
library(SuperLearner)

# bring in data from https://www.fieldingbible.com/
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

To estimate the causal effect of interest we use two approaches that attempt to account for differences between plate appearances, inverse probability weighting (IPW) and augmented inverse probability weighting (AIPW). Inverse probability weighting uses the estimated probability of attempting bunt to re-weight observations. This re-weighting procedure makes the population of plate appearances more comparable between teams that chose to bunt vs. those which swing away based on the regression variables we chose to include. 

Augmented inverse probability weighting combines propensity score weighting with an outcome regression model. Not only do we integrate the re-weighting procedure but we additionally try to capture the relationship between the outcome of interest, winning the game, as well as the relevant predictor variables we believe to influence that outcome on each plate appearance. This additional outcome regression component can potentially help us get a better handle on the uncertainty around our estimate of the ATE, that is we can get a tighter confidence interval. 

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

## Results

The analysis uses MLB plate appearance data from the 2020–2025 seasons. We identified 958 situations in which the away team failed to score in the top half of an extra inning while the game remained tied, leaving the home team with the opportunity to bat with a runner on second base.

The estimated average treatment effects were positive across both methods.

| Method | ATE | SE | 95% CI |
| :--- | :---: | :---: | :---: |
| Augmented inverse probability weighting (AIPW) | 0.13 | 0.03 | (0.06, 0.20) |
| Inverse probability weighting (IPW) | 0.14 | 0.04 | (0.06, 0.23) |
| Naive sample means | 0.14 | 0.06 | (0.02, 0.27) |


The AIPW estimate suggests that bunting increases the home team's probability of winning by approximately 13 percent compared with swinging away. Additionally AIPW produces smaller standard errors than the naive comparison and the IPW, suggesting that accounting for differences between plate appearances using the additional regression variables can improve precision. These results seem to be telling us that bunting may be a considerably more effective strategy in extra innings under the current MLB rules than traditional evaluations  would suggest.


## Additional considerations


Any statistical analysis relies on background assumptions of varying kinds. Because this analysis uses observational data i.e. data which did not come from a controlled experiment the results are based on specific considerations we believe to be true and can never be tested empirically. One assumption specifically, referred to as no unmeasured confounding is perhaps most important. 

In practical terms the no unmeasured confounding assumption means that there are no additional unobserved factors that simultaneously influence the decision to bunt and the probability of winning beyond those that we have decided to include. This is a strong assumption. Two examples of other factors which were not included could be managerial tendencies to bunt or the individual players skill at laying down a bunt. 

Does this mean that the analysis is useless? No, observational studies are a major tool in science generally. But we need to be cautious in interpreting the results. We should regard these estimates as evidence either for or against the decision to bunt which can be further improved on by additional data, other models, sensitivity analysis and the opinion of subject matter experts, not as definitive mathematical proof. 


## Conclusion

For years baseball analytics has emphasized the importance of minimizing plays which generate outs and maximizing run production. This has contributed to the decline of traditional small ball strategies, including the sacrifice bunt. Rules changes like the introduction of the ghost runner provide an opportunity to reintroduce old tactics as powerful tools. With a runner already in scoring position and only one run potentially needed to win, advancing that runner at the cost of an out may be considerably more valuable than it would be in other game situations. Our analysis suggests that bunting during the first plate appearance of an extra inning can increase the home team's probability of winning.



