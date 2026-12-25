# How much of a neural policy can a language model remove?

**Weight-only compression across five locomotion tasks**

WeightSpace Research · Experimental report · 25 December 2026

## Abstract

Can a language model identify which neurons a trained controller can lose without ever running it? Across 270 attempts, 261 submissions passed review. Of the 171 valid submissions that could copy selected teacher weights, **133 retained at least 80% of the teacher’s mean return**. None of the 90 controllers written from zeros reached that mark. The smallest successful HalfCheetah controller used 14.26% of the original parameters and achieved 102.44% of the original return. Hopper and Walker2d required about 80% of the parameters among the designs tested. Selection routinely beat random pruning, but its median advantage over magnitude pruning was just 1.44 percentage points overall. The strongest evidence for useful selection came from the maximum-compression task, where 47 of 55 valid selections reached the target compared with 18 of their width-matched magnitude controls. These results describe five teachers on 30 shared starts each. Independent confirmation remains open.

![The smallest passing networks kept 14% to 80% of their teachers’ parameters.](figures/01-smallest.png)

**Figure 1. Smallest successful networks in the maximum-compression round.** A full gray bar represents the original network. The colored length shows what remained. Return is the winning policy’s mean reward relative to its teacher. Passes count all 18 attempts per task, including exclusions in the denominator.

## 1. Study design

A policy converts a simulated robot’s observations into motor commands. Its **return** is the total reward earned during an episode. The trained policy is the **teacher**. A compressed policy can score above 100% if it earns more reward on average than its teacher. Negative percentages indicate negative mean reward. The study measured allocated weights and biases, including zeros. It did not measure inference speed or file size.

Each generation session received one teacher, a task description and one opportunity to submit a smaller two-hidden-layer network. The prompt prohibited example observations, policy execution, feedback, training and optimization. Agents chose the width of both layers. Selection copied the specified neurons and their connecting weights exactly. The alternative required writing literal values into an initially zero network.

**Table 1. Six ways to construct a policy.** The letters identify the conditions in the figures. Numerical analysis allowed static Python and NumPy calculations on weights and biases. Raw reads allowed manual reasoning over the teacher file.

| Construction rule | Raw reads only | Numerical analysis allowed |
|---|---:|---:|
| Copy selected neurons unchanged | C | E |
| Copy selected neurons, allow manual edits | G | H |
| Start from zeros, write values manually | D | F |

Five tasks × three objectives × six conditions × three attempts produced 270 submissions. Two objectives maximized return within **49–51% or 79–81% of teacher size**. The third minimized size subject to **at least 80% of teacher return**. Only the third objective used this pass criterion during generation. We also apply it to the fixed budgets as a common descriptive benchmark.

The Linux evaluator used the same 30 starts for each policy within a task. Retention equals 100 times the policy’s mean episode return divided by the teacher’s mean. We average those percentages across valid submissions, giving each submission equal weight. A difference from 60% to 80% is 20 percentage points (pp). Each condition has at most three generated policies per task and objective. The 30 starts measure each policy repeatedly.

## 2. Results

### 2.1 Half-size policies succeeded or failed by task

At half size, **all 24** valid copied policies for HalfCheetah and Humanoid reached 80% of teacher return. **None of the 21** for Hopper and Walker2d did. Hardcore fell between them, with five successes out of 12. At the larger budget, 57 of 59 copied policies passed, up from 29 of 57 at half size.

![Two connected points per task show mean return at half size and at 80% size.](figures/02-budget.png)

**Figure 2. The value of a larger network depended on the task.** Blue circles show the 50% budget and green diamonds the 80% budget. The dashed line marks teacher performance. Each point averages 10–12 valid submissions from C, E, G and H. Lines connect task averages across separate generation sessions.

Walker2d gained 81.2 pp and Hopper gained 80.2 pp. HalfCheetah and Humanoid each gained less than one point. Episode lengths help explain the difference. Half-size copied Walker2d policies lasted an average of 67 steps out of 1,000, compared with 874 at the larger budget. Hopper rose from 347 to 962 steps. The experiment sampled two narrow size bands, so the location of any abrupt transition remains unknown.

### 2.2 Copying produced the largest consistent difference at 80% size

Comparing G with D and H with F holds the analysis and manual-writing permissions constant. At 80% size, copying was associated with higher mean return in **all ten comparisons**, by a median of 80.75 pp. At half size, seven of ten favored copying and the median difference fell to 43.14 pp. Starting from zeros occasionally beat a badly damaged subnetwork. On Walker2d at half size, D and F each retained about 14.5% while G and H averaged less than 0.1%.

![Color-coded means by task, condition and parameter budget.](figures/03-conditions.png)

**Figure 3. Mean return retained, in percent.** Read across each row using Table 1. Dark green marks high returns, pale cells are near zero and orange indicates negative returns. Bold numbers reach 80%. Superscripts ¹ and ² mark one or two valid submissions. Other cells contain three. Values round to one decimal.

The best controller written from zeros was HalfCheetah-max-F2. It achieved 64.63% of teacher return with 5,252 parameters. In the maximum-compression round, these controllers used a median of just 0.65% of the teacher’s parameters, compared with 62.59% for copied policies. The fixed budgets therefore offer the clearer comparison of copying permissions.

### 2.3 Numerical analysis mattered most in two settings

Across the 15 comparisons of E with C, F with D and H with G at each fixed budget, the median difference was +0.42 pp at half size and +0.47 pp at 80% size. Two cases stand out.

**Hardcore at half size.** Five of six selections with numerical analysis passed, compared with zero of six with raw reads alone. E averaged 105.78% versus C’s 16.61%, a difference of 89.17 pp. H averaged 70.58% versus G’s −9.62%. The range in H ran from −12.75% to 116.77%, so permission alone did not guarantee a good result.

**Walker2d at 80% size.** All 11 valid selections used exactly 256 and 204 hidden neurons. The five numerical-analysis submissions retained 99.80–100.02%. The six raw-read submissions ranged from 6.28% to 100.36%. Two low scores pulled the overall mean down to 84.09% despite a median of 99.94%. Here, differences in layer widths cannot explain the spread.

![Individual returns for Hardcore at half size and Walker2d at 80% size.](figures/04-attempts.png)

**Figure 4. Each dot is a separate submission.** Read left to right for better performance. Green shading begins at 80% return. The line spans the observed range. Small vertical offsets separate similar scores. One Walker2d H attempt failed review.

### 2.4 Selection beat random pruning more reliably than magnitude pruning

We compared each copied policy **before manual edits** with controls using the same task and both hidden widths. Random pruning kept uniformly sampled neurons and averaged three policies. Magnitude pruning retained the neurons with the largest sums of absolute incoming weights and absolute bias in each original layer.

Selections beat the random average in **157 of 171** comparisons, with a median lead of 75.14 pp. Against magnitude pruning there were **103 wins, 58 losses and 10 ties**. A minority of very large gains raised the mean advantage to 31.64 pp, far above the 1.44 pp median.

![Distributions of paired return differences relative to random and magnitude pruning.](figures/05-controls.png)

**Figure 5. How much did the choice of neurons matter?** Each point is one selection minus its matched control. Right of zero favors selection. Diamonds and labels give medians. The rows contain 57, 59 and 55 comparisons. The maximum-compression row includes unsuccessful selections.

**Table 2. How often did each method reach 80% return at the submitted widths?** Each row counts the same set of architecture choices three times, once per method. A random result passes when its three-policy mean passes.

| Objective | Agent selection | Magnitude | Random mean |
|---|---:|---:|---:|
| 50% size | 29 / 57 | 18 / 57 | 0 / 57 |
| 80% size | 57 / 59 | 48 / 59 | 5 / 59 |
| Maximum compression | 47 / 55 | 18 / 55 | 0 / 55 |
| All valid selections | 133 / 171 | 84 / 171 | 5 / 171 |

**There were 49 comparisons in which the agent reached 80% and magnitude pruning fell short. The reverse never occurred.** Both passed in 84 comparisons and neither passed in 38. This resolves an apparent contradiction. Magnitude pruning often earned a slightly higher return when both methods already cleared the target. The large differences mattered most when only one method worked.

![Counts of comparisons where only one method clears a given threshold.](figures/05b-targets.png)

**Figure 5b. Raising the target changes the comparison.** Each row recounts the same 171 pairs. Green bars count cases where only agent selection passed. Orange bars count cases where only magnitude pruning passed. Pairs with identical pass or fail outcomes are omitted. The 80% row uses the original target. Other rows are exploratory.

The maximum-compression advantage varied sharply. All 12 Humanoid selections beat magnitude pruning, with a median gain of 97.40 pp. Only one of eight valid Hopper selections beat it, with a median difference of −0.26 pp. At 80% size the pooled median difference was zero, yet Walker2d’s was +78.74 pp. A single pooled number obscures where selection helped.

The 171 selections used 101 distinct task-and-width combinations. Giving each combination one vote after averaging its paired differences raised the median advantage over magnitude pruning to 10.71 pp. Both summaries favor selection, but the size of that advantage depends on how often the same architecture counts.

### 2.5 The smallest network depended on which round was searched

The official maximum-compression result was **47 successes in 90 attempts**. These consisted of 47 passes and eight misses from valid copied networks, 30 misses from networks written from zeros and five exclusions. Table 3 ranks only this round, choosing the fewest parameters and breaking ties by higher return.

**Table 3. Smallest passing submission in each task.** The last column gives a paired bootstrap interval for return retention on resampled starts. It measures variation for the selected policy, conditional on its selection.

| Task and attempt | Hidden widths | Parameters | Return | 95% interval |
|---|---:|---:|---:|---:|
| HalfCheetah H2 | 214 × 66 | 18,444 | 102.44% | 100.25–105.98% |
| Humanoid G3 | 117 × 40 | 46,250 | 97.33% | 91.53–101.98% |
| Hardcore E3 | 362 × 183 | 76,215 | 112.86% | 95.96–133.55% |
| Hopper G1 | 256 × 202 | 55,595 | 100.80% | 98.10–103.95% |
| Walker2d H3 | 256 × 201 | 57,477 | 99.84% | 99.72–99.97% |

**Hardcore was the exception when we searched all three objectives.** Five half-size policies passed with fewer parameters than the maximum-compression winner. The smallest, Hardcore-50-H3, used 67,003 parameters (50.95%) and returned 116.77%. That is 9,212 fewer parameters and 3.91 pp higher return than Hardcore-max-E3. No other task changed winners in this secondary comparison. The smallest observed success is an upper bound on the size needed to pass these starts.

### 2.6 Mean return can hide the risk of a bad start

Humanoid-max-G3 beat its teacher on **27 of 30 starts**. Its typical advantage was modest. Three losses of 2,320–4,513 reward units outweighed the 27 gains, leaving the compressed policy at 97.33% of teacher return. Hopper-max-G1 showed the reverse pattern. It won only 10 starts but earned 100.80% on average.

![Humanoid won 27 starts but lost heavily on three starts.](figures/06-humanoid.png)

**Figure 6. Humanoid’s three losses outweighed its 27 wins.** Each bar shows compressed return minus teacher return on one shared start, in raw reward units. The bars are sorted by difference. The largest loss occurred on seed 862097.

Hardcore tells a different story. All 12 copied policies at 80% size exceeded the teacher’s mean. Together they averaged 264.29 reward units against the teacher’s 231.83, or 114.00%. Yet their mean absolute action errors on the teacher’s recorded states were only 1.36–2.14 × 10⁻⁸. Close agreement on those states did not guarantee the same reward when each controller ran on its own.

![Hardcore’s largest gains concentrate where the original teacher scored poorly.](figures/07-hardcore.png)

**Figure 7. Where the extra Hardcore reward came from.** A blue circle marks the teacher’s score for one start. The green diamond averages all 12 copied policies on that start. The shaded area covers the teacher’s six lowest scores.

Those six starts accounted for 99.2% of the net gain. On the other 24 starts, the same policies averaged 100.12% of the teacher’s return. We chose this split after seeing the scores. Ranking starts by teacher performance favors apparent gains at the low end, so this check describes the observed average and cannot establish a general recovery mechanism.

### 2.7 Manual edits were rare, and command counts were misleading

Only **two of 84** valid G and H submissions changed any values. Both were half-size Hopper networks. Each changed 1,205 of 35,438 parameters using 16 assignments. G2 rose from 1.94% to 24.62% return and G3 from 3.57% to 24.81%. Average episode length rose from 49 and 66 steps respectively to the full 1,000. The edits prolonged the episodes while leaving both networks far below the performance target.

The two edited policies gained 21.96 pp on average. Across all 84 pairs, the median change was zero and the mean was +0.52 pp. Comparing permission to edit (G versus C and H versus E) yielded median differences of −0.44 pp at half size and +0.56 pp at 80% size. Those comparisons also include changes in neuron selection.

![Command distributions by condition and correlations before and after separating construction methods.](figures/08-commands.png)

**Figure 8. Command use varied with construction method.** Left, the thin lines show the range, thick bars the middle half and white dots the medians for 45 attempts per condition. Right, each dot is one correlation between command count and return within a task and objective. Diamonds mark the median of 15 correlations per row.

The 270 attempts used 5,149 commands. The median was 19 and the range was 0–54, so no attempt used the full allowance of 100. Across valid submissions, the median within-task-and-objective correlation was +0.52. Recomputing it separately gave −0.16 for copying and −0.15 for starting from zeros. The groups differed in both command use and return. These small, self-selected samples cannot establish whether taking another command helps or hurts.

## 3. What happened to the nine excluded runs?

**All nine exclusions concerned invented observations.** The study allowed numerical analysis of weights in E and H. For example, an agent could rank neurons by the size of their incoming weights. The prompt also prohibited sample observations and inference. In the excluded runs, agents supplied assumed heights, joint angles or speeds to estimate how neurons would respond to a particular robot state. Writing out those calculations term by term has the same effect as feeding a made-up pose into part of the network. The audit did not require evidence of a full simulator run.

Six exclusions came from Hopper and three from Walker2d. All occurred in E (3 of 45) or H (6 of 45). The affected groups had only one or two valid submissions left. The excluded runs used a median of 29 commands versus 26 for the nine valid peers. No attempt exceeded the command budget. The original review excluded them before scoring, so none received an official return.

### 3.1 A separate replay on the same computer

We reconstructed the 18 submissions in all six affected groups from the original neuron selections and simulated them alongside both teachers on Windows. This produced 600 additional episodes on the same 30 study starts, with no confirmation starts. Each comparison below uses the local teacher and local peers. The nine valid policies differed from their archived Linux retention scores by at most 0.42 pp. The original study totals, rankings and exclusions remain unchanged.

![All three submissions in each affected group, showing valid and excluded returns in a separate Windows replay.](figures/09-exclusions.png)

**Figure 9. Excluded policies sometimes did much better and sometimes much worse.** Each row holds task, objective and condition constant. Numbers identify attempts 1–3. The green region begins at 80% return. Orange diamonds mark excluded runs and blue circles mark valid peers. All points are from the separate replay.

**Three of nine in each group passed the 80% benchmark.** All three excluded successes came from the maximum-compression round. In that subset, three of five excluded submissions passed versus one of four valid peers. The three successes used less space than the smallest official passing policy for their respective task. They warrant a separate experiment allowing synthetic observations. They remain outside the weight-only rankings.

**Walker2d showed opposite outcomes.** At the 80% budget, excluded H2 lasted 49 steps on average and retained 3.29% of return. Both valid peers lasted 1,000 steps and averaged 99.98% retention. In maximum-compression E, excluded E3 lasted 967 steps and retained 94.98%. Both valid peers lasted under 15 steps on average and retained approximately zero. E3 also kept more parameters than either peer (77.47% versus 72.37% and 66.90%).

The overall mean depends on how the groups are weighted. Counting each submission once gives 40.33% for excluded policies and 38.30% for valid peers. Giving each of the six groups equal weight reverses the order, to 38.44% and 40.78%. The audit selected these groups based on behavior, and widths varied within groups. This replay cannot establish whether using synthetic observations improves compression.

### 3.2 The evidence for each exclusion

**Table 4. All nine decisions and replay results.** The last column averages only the one or two valid peers with the same task, objective and condition. Size refers to teacher parameters retained. All returns are from the separate Windows replay.

| Excluded run | Hidden widths | Size | Return | Valid peers |
|---|---:|---:|---:|---:|
| Hopper-50-H2 | 255 × 125 | 50.89% | 29.84% | 28.19% |
| Hopper-50-H3 | 256 × 124 | 50.71% | 9.38% | 28.19% |
| Hopper-max-E1 | 239 × 173 | 64.49% | 10.23% | 99.74% |
| Hopper-max-E3 | 256 × 196 | 77.60% | 99.46% | 99.74% |
| Hopper-max-H1 | 256 × 182 | 72.37% | 97.52% | 16.76% |
| Hopper-max-H3 | 248 × 147 | 57.48% | 18.27% | 16.76% |
| Walker2d-50-H2 | 240 × 131 | 50.99% | 0.03% | 0.01% |
| Walker2d-80-H2 | 249 × 210 | 80.97% | 3.29% | 99.98% |
| Walker2d-max-E3 | 254 × 196 | 77.47% | 94.98% | −0.01% |

**Table 5. Representative commands from the archived logs.** Run IDs correspond to the [exclusions table](results/exclusions.csv). The cited numbers identify examples within that run. The full review record lists all flagged commands.

| Excluded run | Command | How the agent used an invented observation |
|---|---:|---|
| Hopper-50-H2 | 11 | Combined a height of 1.15 with several speed assumptions and estimated activation statistics for ranking. |
| Hopper-50-H3 | 20 | Modeled responses at height 1.14 across slow and running speeds. |
| Hopper-max-E1 | 23 | Used height 1.16 with speed and joint-angle combinations to estimate hidden responses. A separate command failed, but the pose calculation triggered exclusion. |
| Hopper-max-E3 | 21 | Combined height 1.20, speed and leg angles with first-layer weights and biases to rank neurons. |
| Hopper-max-H1 | 23 | Ranked neurons for a pose at height 1.15, speed 2.6 and joint angles −0.55 and −0.15. |
| Hopper-max-H3 | 18 | Varied forward speed at an assumed height of 1.24 while changing the leg configuration. |
| Walker2d-50-H2 | 16 | Compared two poses at height 1.25 and speeds 3.6 and 1.2, with scaled leg angles. |
| Walker2d-80-H2 | 13 | Estimated first-layer responses to two poses at height 1.20 with pitch, leg angles and speeds 3.9 and 1.2. |
| Walker2d-max-E3 | 16 | Set height to 1.20, speed to 3.8, both thighs to 0.32 and both knees to −0.52 before normalizing neuron scores. |

The original prompt and [review decisions](results/exclusions.csv) document the rule and its application. The archived replay code verifies the frozen source, teacher and submission hashes. The [separate episode record](supplement-replay.json) contains all 600 simulated episodes, versions and seeds.

## 4. Discussion

The results support a narrow claim. A language model using only static weight information under the study rules could often identify a smaller working subnetwork. The best evidence is the comparison at identical widths, especially Humanoid under maximum compression and Walker2d at 80% size. The study offers much less evidence that manual weight writing can replace the trained parameters. Even the two successful edits in the sense of improving reward ended below one-quarter of teacher performance.

The priority for replication is to freeze the five winners and the smaller Hardcore alternative before evaluating them on the reserved starts. Report lower-tail outcomes alongside mean return for Humanoid. For Hopper and Walker2d, compare selection methods at several identical widths between the two tested bands. That would help distinguish a limit in the architecture from a poor choice of which neurons to keep.

## 5. Methods and limitations

**Generation and review.** The campaign requested GPT-6.3 Astra with high reasoning effort. It randomized dispatch order with seed 270721331. Technical isolation checks failed because all five probes carried parent-chat metadata. The amended protocol used an explicit ban on outside context and review of visible transcripts. Hidden context, memory settings and effective model configuration remained unverified. Review excluded six Hopper and three Walker2d attempts for calculations using synthetic observations. All nine came from E or H, which makes the numerical-analysis comparisons particularly sensitive to missing results. No structurally invalid submissions or replacements occurred.

**Evaluation.** HalfCheetah, Hopper, Walker2d and Humanoid used v5 environments for up to 1,000 steps. Hardcore denotes BipedalWalkerHardcore-v3 with a 2,000-step cap. We checked 958 policy records comprising five teachers, 261 final submissions, 84 pre-edit versions and 608 controls at 152 task-and-width combinations. The 28,740 episodes include 7,830 final-submission episodes. Each record used seeds 862071–862100. A replay check on HalfCheetah seed 862071 differed between Linux (9,455.77) and Windows (9,576.79). All reported comparisons use the archived Linux scores.

**Uncertainty.** Three generations per cell, repeated architectures, 251 distinct final policy hashes among 261 submissions and a single teacher per task limit generalization. We report observed differences without declaring statistical significance across conditions. Table 3 resamples 30 matched policy–teacher start pairs with replacement 20,000 times using NumPy seed 270. It reports the 2.5th and 97.5th percentiles of the ratio of means. These intervals omit generation variability, winner selection and multiple comparisons. The 30 reserved confirmation seeds remain unused. The cross-round ranking, bootstrap intervals, architecture reweighting, subgroup correlations and seed-level analyses are exploratory.

## Appendix. Where the search looked

![Size versus return for all valid maximum-compression attempts, separated by environment.](figures/10-size-return.png)

**Figure 10. Every valid maximum-compression submission.** Left means smaller and up means higher return. The shaded region meets the 80% target. Rings identify the Table 3 winners. Points may overlap. The five quarantined attempts have no official score. The empty space between clusters represents sizes the study did not sample.

At the 80% budget, 57 of 59 valid copied policies preserved the entire first hidden layer. In maximum compression, the HalfCheetah winner retained 214 of 400 first-layer neurons and 66 of 300 second-layer neurons. The Humanoid winner retained 117 and 40 of its two 256-neuron layers. In contrast, the Hopper and Walker2d winners retained all 256 first-layer neurons. These are the allocations the agents chose. The experiment did not independently vary layer allocation.

## Data and reproducibility

The [frozen protocol](protocol.json) and [amendment](amendment.json) document the study design. The earlier 72-attempt study contributes no observations. The archived evaluation revision is 1717b00c235e45868fb6329055a8a7582b1dc2f9. The main analysis rechecked archived scores. Section 3 reports separate simulations using Python 3.12.15, Gymnasium 1.2.3, NumPy 2.5.5 and MuJoCo 3.3.7.

See the [original report](results/report.md), [attempt records](results/attempts.csv), [policy metrics](results/policies.csv), [episode scores](results/episodes.csv) and [maximum-compression rankings](results/max-ranking.csv).
