# First-Serve Advantage in ATP Singles

15 分钟英文 screencast 讲稿。时间码为整段视频的累计时间，引用块是口播，斜体是屏幕提示。每次交接后，下一位讲者先报自己的姓名。

录制前完整运行并保存 [Jupyter Notebook](../src/ds_project/atp_first_serve.ipynb)。录制时在安静环境中共享带输出的 Notebook，以便直接展示公式、表格和图，只采集屏幕和声音。提交视频链接或视频文件。[课程评分要求](data_communication_evaluation.pdf)

| 时间 | 讲者 | 评分项与 Notebook 章节 | Git 分工依据 |
| --- | --- | --- | --- |
| 00:00–05:00 | Eric Cheung | Question / Estimand、Causal Model、Statistical Model，§§1–3 | `0b14a7a` 写入研究问题与数据说明，`9ffdefe` 完成因果与统计模型 |
| 05:00–08:45 | Xingyu Li | Validation、Real Data Analysis 的数据准备，§§4–5 | `e10e48b` 实现模拟验证与真实数据准备 |
| 08:45–15:00 | Alvin Shih | Real Data Analysis 的拟合、诊断和结果，Future Directions，§§6–9 | `8328fc9` 完成后验分析、预测检验、结论和未来工作 |

分工与 `85ec6f0` 中更新的 Notebook §10 成员贡献表一致。

## 第一部分 · Eric Cheung · 00:00–05:00

### 00:00–01:45 · 1. Question / Estimand

*打开 Notebook 标题和 §1。读到 75% 和 70% 时，指向一发得分率的定义。*

> Hi, I’m Eric Cheung. Our project asks how much a player’s chance of winning changes when they gain an edge on first-serve points. We focus on completed best-of-three ATP singles matches played on outdoor hard courts between two right-handed players, from 2022 through 2025. The match records come from the TennisMyLife database.
>
> Each match has two players, labeled A and B by a seeded coin flip. First-serve conversion is the share of points a player wins once their first serve lands in. If A wins 75 percent of those points and B wins 70 percent of theirs, A’s advantage is 5 percentage points. Our question is what happens to A’s win probability if that gap goes from 5 to 15 points, or increases by the same 10 points from another starting gap.
>
> The quantity we want to estimate is the average change in Player A’s win probability, in percentage points. We compare each match at its original gap and at a gap 10 points higher, keeping its pre-match ranking difference fixed. Then we average those changes across matches whose shifted gap stays within the overall observed range.

### 01:45–03:15 · 2. Causal Model

*停在 §2 的 DAG。依次指向排名到一发优势、排名到胜负、一发优势到胜负的箭头。*

> This diagram has three variables. At the bottom, S is A’s first-serve conversion advantage, and W is one if A wins the match and zero if B wins. At the top, R is A’s pre-match ranking advantage. We take the natural log of B’s rank divided by A’s rank. A positive value means A is ranked higher, since a smaller ATP rank number is better. Ranks 20 versus 40 give the same gap as ranks 100 versus 200.
>
> The first arrow says that underlying skill, as reflected in rank, can help a player win more points on their own first serve and return the opponent’s first serve. The second arrow represents other ways that skill helps win matches, such as through second serves and rallies. The third arrow is the relationship we’re investigating. Winning more first-serve points can help win games, sets, and eventually the match.
>
> In this diagram, rank is a confounder because it sits on the backdoor path between serve advantage and winning. We adjust for rank to block that path in the model. Rank is a proxy for skill, and current form or injury could still influence both the serve gap and the match result.

### 03:15–05:00 · 3. Statistical Model

*打开 §3 的模型公式，再指向 prior predictive 图和 §3.3 的平均概率差公式。*

> We use Bayesian logistic regression with a Bernoulli likelihood because a completed match gives one binary outcome. The log-odds of an A win are the intercept plus a serve term and a rank term. We scale S so that one unit represents 10 percentage points of first-serve advantage. The inverse-logit converts those log-odds to a probability between zero and one. The model treats match outcomes as conditionally independent given the predictors and coefficients.
>
> We use independent normal priors with mean zero. The intercept has a standard deviation of 1.5, and both slopes have a standard deviation of 1. Random A and B labels motivate centering the baseline at a 50 percent win probability when the two predictors are zero. In our prior simulations at equal ranks, a 10-point increase in the serve gap gave a central 90 percent interval of roughly minus 29 to plus 30 percentage points for the probability change. That shows how much uncertainty the prior allows before we see the matches.
>
> For every posterior draw, we calculate the two predicted win probabilities at the same rank gap and average their differences. We fit a second version on the same data with just the serve term to see how the answer changes when we omit ranking. Xingyu will show how we tested the adjusted model on simulated data and then prepared the real matches.

## 第二部分 · Xingyu Li · 05:00–08:45

### 05:00–07:05 · 4. Validation on Simulated Data

*打开 §4。先展示模拟参数，再放大 posterior recovery 图和参数表。指出虚线与阴影。*

> Hi, I’m Xingyu Li. I worked on model validation and data preparation. We started with 3,000 simulated matches so we could compare the fitted coefficients with known values. We generated a ranking gap for each match, then used it to help generate a first-serve conversion gap. We also used both gaps to generate each match’s win probability. So in the simulation, ranking affects serve conversion and also has its own direct role in the match outcome, as in the diagram Eric just showed.
>
> We set the intercept to zero, the serve coefficient to one, and the rank coefficient to 0.45. We drew the match results from those win probabilities and then fitted the adjusted PyMC model to the simulated results and predictors. In this figure, the orange dashed line is the true parameter value, the blue outline shows the posterior density, and the shaded area marks the central 90 percent credible interval.
>
> Reading across, the posterior means were about minus 0.05 for the intercept, 1.03 for serve, and 0.41 for rank. All three true values fell within their intervals. The ranking coefficient came out a little below its true value, which is plausible for a single simulated sample. This exercise shows that our fitting procedure can recover the parameters in a setting generated by the assumed model.

### 07:05–08:45 · 5a. Real Data Analysis — Data Preparation

*滚到 §5 的清洗输出。指向保留场次及 `a_won`、`first_serve_advantage_10pp`、`rank_advantage` 三列。*

> The four annual files contained 11,932 match records. We filtered them to the surface, setting, format, and handedness in our question. We required a usable score and excluded records marked as retirements, walkovers, or defaults. We also required valid pre-match rankings, player IDs, and serve counts for both players. In particular, each player needed at least one landed first serve so their conversion rate could be computed.
>
> These checks left 2,649 matches. We used a seeded coin flip to map the winner and loser fields to Players A and B, then computed the binary outcome, the scaled serve gap, and the log rank ratio shown here. All three variables are expressed from Player A’s perspective, and Player A can be either the winner or the loser.
>
> For the average probability comparison, we flagged matches where adding 10 points would push the gap above the maximum observed in the sample. Two matches fell outside the range after the shift. We still used all 2,649 matches to fit both models, and used the same 2,647 eligible matches to average the probability changes. I’ll hand over to Alvin for the analysis and results.

## 第三部分 · Alvin Shih · 08:45–15:00

### 08:45–10:05 · 5b. Real Data Analysis — Posterior Fit and Diagnostics

*打开 §6 的两张后验汇总表和 trace plots。指向 `r_hat`、`ess_bulk` 和四条链的轨迹。*

> Hi, I’m Alvin Shih. I worked on fitting the two models to the real matches, checking the results, and interpreting what we found. The adjusted model includes the serve gap and the pre-match rank gap. The unadjusted model uses only the serve gap. For each model, we ran four Markov chains in PyMC and kept 8,000 draws after warmup.
>
> The diagnostic tables show R-hat values of 1.00 to two decimal places for every coefficient. R-hat compares variation within and between chains. Values near one indicate that the chains are sampling consistently. Bulk effective sample sizes ranged from about seven thousand to eight thousand three hundred. In the adjusted model’s trace plot, the four chains move around the same region and their marginal distributions largely overlap. Together, these checks support using the draws to summarize the posterior.

### 10:05–11:40 · 5c. Real Data Analysis — Posterior Predictive Checks

*停在 §7 的双面板图。先指左图黑点、曲线和两层色带，再指右图的虚线。*

> Next we asked whether the fitted model could reproduce the win patterns in these matches. In the left panel, we group the matches into 12 bins by first-serve advantage. The black dots are the observed win rates. The blue line is the posterior mean win probability in each bin. The darker band shows uncertainty in the model’s expected win rate. The lighter band shows what we might see if we replicated the match outcomes. It is wider because those replications also include the randomness of binary wins and losses.
>
> The model follows the rise in observed win rates as the serve advantage increases. Two middle bins stand out above the blue line. They correspond to gaps around minus 8 and plus 11 percentage points, and both dots are near the upper edge of the predictive band. On the right, Player A’s overall observed win rate of 48.8 percent is close to the center of the replicated distribution. These checks describe fit across the observed sample.

### 11:40–13:30 · 5d. Real Data Analysis — Answer and Role of Confounding

*打开 §8.2 的并排图。主要停在右图，依次指向蓝色调整后分布和红色未调整分布，读完两个估计及区间。*

> Here is the answer on the win-probability scale. For the 2,647 matches eligible for the shift, a 10-percentage-point increase in the first-serve conversion gap corresponds to an average win-probability increase of 21.65 percentage points after adjusting for pre-match ranking. The 94 percent credible interval runs from 21.02 to 22.25 points. That’s the blue distribution on the right.
>
> With ranking omitted, the estimate is 22.65 points, with a 94 percent credible interval of 22.17 to 23.12. Adding ranking lowers the estimate by about one percentage point. The direction is consistent with the backdoor path in the diagram. Higher-ranked players can have both a serve edge and other advantages that help them win. The two models show how much the fitted contrast changes when we account for measured ranking.
>
> To put the average in context, the adjusted model predicts about 49 percent for equally ranked players with a zero serve gap and about 86 percent after a 10-point shift. Our main estimate averages over different starting gaps and rankings. A causal reading relies on a well-defined serve shift, overlap at comparable ranks, and adequate control of common causes. Our range check uses the pooled sample, so overlap at comparable ranks remains an assumption.

### 13:30–15:00 · 6. Future Directions

*滚到 §8.3 和 §9，按口播顺序指向四个后续方向。最后把画面停留在 §9。*

> We see four ways to extend the analysis. First, the conversion rate starts once the first serve lands. Adding first-serve accuracy and second-serve conversion would help us study the trade-off between serving aggressively and keeping the ball in play.
>
> Second, ATP rank can miss short-term form and surface-specific skill. A pre-match, surface-specific Elo rating would give us another way to adjust for those differences. With clay and grass matches, or best-of-five formats, we could ask how the estimated relationship varies across settings.
>
> Third, the same players appear in many matches. A hierarchical model could account for that dependence and estimate whether the relationship varies across players.
>
> Fourth, match-wide statistics combine low-pressure points with break points and hide feedback from the evolving score. Point-by-point data would let us model how the score before a serve affects the point and how winning that point changes the rest of the match.
>
> In this sample, the rank-adjusted model estimates a 21.65-percentage-point average increase in win probability for a 10-point increase in first-serve conversion advantage. Thanks for watching.

### 录制核对

- §8.2 的 ATE 输出标为 `94% HDI`，相应代码取第 3 和第 97 百分位。上面的口播使用「94% credible interval」。§7 的两层色带也由对应百分位计算。
- 讲稿将约 1 个百分点表述为两种模型估计的差异。因果解释依赖于 §3.3 的假设，整体范围筛选只检查一发优势的整体取值范围。
