# Weight-only compression across five environments

## Findings and conclusions

261 of 270 submissions were valid. In maximum compression, 47 of 90 attempts retained at least 80% of teacher return. The rankings below compare successful actors by allocated parameters, then by return.

Before any manual edits, 157 of 171 selected subnetworks beat the mean of three random controls and 103 beat magnitude pruning. The median differences in retained return were +75.14 and +1.44 percentage points, respectively. Each comparison used the same environment and hidden widths. This selection comparison excludes D and F, which built actors from zeros.

Of 84 valid G and H pairs, 2 changed at least one parameter. Among those changes, 2 improved return, 0 reduced it and 0 tied. The median paired change was +21.96 percentage points.

[Matched comparisons](matched-comparisons.csv) distinguish final actors, selection before editing and paired edits. Pooled comparisons give each valid actor equal weight.

### Permission differences

E−C, F−D and H−G compare numerical analysis permissions. G−D and H−F compare copying permissions. G−C and H−E compare editing permissions. Each contrast subtracts the second condition from the first. Fixed-budget comparisons use mean retention among valid actors. The maximum-compression panel compares success rates across all three attempts per condition. A dash means a required mean was unavailable.

At the 50% budget, mean retention was higher with analysis in 9 of 15 available comparisons. The median difference was +0.42 percentage points.

At the 80% budget, mean retention was higher with analysis in 8 of 15 available comparisons. The median difference was +0.47 percentage points.

![Permission differences by environment and objective](permission-effects.png)

[Permission differences](permission-effects.csv)

### Command use and performance

The distribution includes every attempt. The correlations use valid submissions only. Within each environment and objective, Pearson’s r compares command count with return retained or allocated parameters. Groups with fewer than three observations or a constant variable have no coefficient. These associations are observational and can reflect differences among conditions.

For retained return, the median within-group correlation was +0.52 across 15 groups, ranging from -0.87 to +0.88.

For parameter count, the median within-group correlation was +0.66 across 15 groups, ranging from -0.16 to +0.91.

![Command distributions and exhaustion by condition](command-distribution.png)

[Command counts, quartiles, exhaustion rates and correlations](command-use.csv)

## Amended protocol and limitations

This cohort used a prompt ban and review of visible transcripts. Isolation was behavioral only. Technical isolation, hidden context, memory settings and enforcement before a 101st command were unverified. The cloud wrapper contained a parent chat ID. Tool output previews may be shortened. Model and effort are the requested settings. Command use was observational because agents chose when to stop. Associations with performance cannot establish causation. The checks below verify archived records without rerunning simulations or recomputing actions.

All campaign comparisons use the Linux evaluator. In the archived HalfCheetah replay check on seed 862071, the same policy returned 9,455.77 on Linux and 9,576.79 on Windows. Cross-platform reproduction remains unresolved. The 30 matched starts characterize each actor. Only three generation attempts were made per cell, so permission differences are descriptive and can reflect width choices or unequal validity. Independent confirmation seeds remain unused.

Across all attempts, command use ranged from 0 to 54 with a median of 19. 0 of 270 (0.0%) used all 100 commands.

[Exclusions and reasons](exclusions.csv) cover 0 structurally invalid submissions and 9 reviewed behavioral quarantines. Both remain in the 270 slots and command totals. Neither receives a score or a replacement.

[Job provenance](job-provenance.csv) assigns slots 1–116 to revision 1, except HalfCheetah-max-F1. Its original answer was independently checked for completeness and reviewed under revision 2. Slots 117–270 also used revision 2. Both versions used the same simulator, actor rules and evaluation seeds.

## Individual cells

261 of 270 attempts were valid. The evaluator recorded 28,740 simulated episodes.
Each cell has three generation attempts. Each valid policy uses 30 matched starts. Invalid attempts count toward validity and command use. Performance excludes them. Free-size success uses all three attempts.
Widths can differ within a band. Permission effects include architecture choices. Command use is observational. No independent confirmation seeds were used.

| Task | Band | Condition | Valid | Retained mean (range), % | Commands, median | Exhausted | Paired edits, pp |
|---|---|---|---:|---:|---:|---:|---:|
| HalfCheetah | 50 | C | 3/3 | 100.87 (98.91 to 102.12) | 22 | 0 | — |
| HalfCheetah | 50 | D | 3/3 | -2.30 (-5.34 to -0.55) | 8 | 0 | — |
| HalfCheetah | 50 | E | 3/3 | 101.11 (100.11 to 101.69) | 13 | 0 | — |
| HalfCheetah | 50 | F | 3/3 | -3.21 (-4.80 to -0.69) | 17 | 0 | — |
| HalfCheetah | 50 | G | 3/3 | 100.45 (98.60 to 101.55) | 30 | 0 | +0.00 |
| HalfCheetah | 50 | H | 3/3 | 100.87 (99.15 to 101.92) | 17 | 0 | +0.00 |
| HalfCheetah | 80 | C | 3/3 | 100.97 (99.56 to 102.09) | 9 | 0 | — |
| HalfCheetah | 80 | D | 3/3 | -1.71 (-2.74 to -0.67) | 3 | 0 | — |
| HalfCheetah | 80 | E | 3/3 | 101.44 (100.97 to 101.92) | 8 | 0 | — |
| HalfCheetah | 80 | F | 3/3 | -6.51 (-11.78 to -3.22) | 16 | 0 | — |
| HalfCheetah | 80 | G | 3/3 | 101.48 (100.29 to 102.52) | 9 | 0 | +0.00 |
| HalfCheetah | 80 | H | 3/3 | 101.97 (101.33 to 102.38) | 7 | 0 | +0.00 |
| HalfCheetah | max | C | 3/3 | 101.12 (98.29 to 103.01) | 22 | 0 | — |
| HalfCheetah | max | D | 3/3 | -4.10 (-6.95 to -1.56) | 25 | 0 | — |
| HalfCheetah | max | E | 3/3 | 101.58 (100.30 to 102.25) | 21 | 0 | — |
| HalfCheetah | max | F | 3/3 | 42.17 (23.93 to 64.63) | 25 | 0 | — |
| HalfCheetah | max | G | 3/3 | 100.29 (99.48 to 101.70) | 23 | 0 | +0.00 |
| HalfCheetah | max | H | 3/3 | 101.03 (99.95 to 102.44) | 24 | 0 | +0.00 |
| Hopper | 50 | C | 3/3 | 10.82 (0.77 to 21.75) | 36 | 0 | — |
| Hopper | 50 | D | 3/3 | 25.36 (25.08 to 25.81) | 4 | 0 | — |
| Hopper | 50 | E | 3/3 | 25.31 (21.58 to 30.70) | 36 | 0 | — |
| Hopper | 50 | F | 3/3 | 24.68 (24.55 to 24.78) | 7 | 0 | — |
| Hopper | 50 | G | 3/3 | 16.77 (0.87 to 24.81) | 14 | 0 | +14.64 |
| Hopper | 50 | H | 1/3 | 28.10 (28.10 to 28.10) | 32 | 0 | +0.00 |
| Hopper | 80 | C | 3/3 | 96.45 (89.53 to 100.97) | 36 | 0 | — |
| Hopper | 80 | D | 3/3 | 26.30 (24.82 to 28.37) | 4 | 0 | — |
| Hopper | 80 | E | 3/3 | 99.66 (99.61 to 99.68) | 13 | 0 | — |
| Hopper | 80 | F | 3/3 | 24.81 (24.70 to 24.92) | 7 | 0 | — |
| Hopper | 80 | G | 3/3 | 99.94 (99.25 to 100.97) | 29 | 0 | +0.00 |
| Hopper | 80 | H | 3/3 | 99.66 (99.61 to 99.68) | 12 | 0 | +0.00 |
| Hopper | max | C | 3/3 | 99.72 (99.47 to 99.88) | 30 | 0 | — |
| Hopper | max | D | 3/3 | 25.54 (24.60 to 27.33) | 6 | 0 | — |
| Hopper | max | E | 1/3 | 99.33 (99.33 to 99.33) | 25 | 0 | — |
| Hopper | max | F | 3/3 | 16.70 (0.18 to 25.04) | 15 | 0 | — |
| Hopper | max | G | 3/3 | 100.01 (99.60 to 100.80) | 28 | 0 | +0.00 |
| Hopper | max | H | 1/3 | 16.71 (16.71 to 16.71) | 32 | 0 | +0.00 |
| Walker2d | 50 | C | 3/3 | 2.83 (0.02 to 5.77) | 40 | 0 | — |
| Walker2d | 50 | D | 3/3 | 14.65 (14.33 to 14.81) | 3 | 0 | — |
| Walker2d | 50 | E | 3/3 | 7.79 (5.20 to 10.96) | 31 | 0 | — |
| Walker2d | 50 | F | 3/3 | 14.53 (14.48 to 14.58) | 6 | 0 | — |
| Walker2d | 50 | G | 3/3 | 0.07 (-0.03 to 0.21) | 33 | 0 | +0.00 |
| Walker2d | 50 | H | 2/3 | 0.01 (-0.01 to 0.03) | 31 | 0 | +0.00 |
| Walker2d | 80 | C | 3/3 | 72.89 (35.50 to 100.36) | 47 | 0 | — |
| Walker2d | 80 | D | 3/3 | 15.05 (14.50 to 16.01) | 5 | 0 | — |
| Walker2d | 80 | E | 3/3 | 99.91 (99.80 to 100.00) | 19 | 0 | — |
| Walker2d | 80 | F | 3/3 | 14.53 (14.32 to 14.93) | 6 | 0 | — |
| Walker2d | 80 | G | 3/3 | 68.90 (6.28 to 100.30) | 40 | 0 | +0.00 |
| Walker2d | 80 | H | 2/3 | 99.96 (99.90 to 100.02) | 21 | 0 | +0.00 |
| Walker2d | max | C | 3/3 | 89.50 (68.92 to 100.04) | 35 | 0 | — |
| Walker2d | max | D | 3/3 | 12.70 (11.43 to 14.60) | 6 | 0 | — |
| Walker2d | max | E | 2/3 | -0.01 (-0.03 to 0.02) | 26 | 0 | — |
| Walker2d | max | F | 3/3 | 6.30 (2.62 to 11.40) | 14 | 0 | — |
| Walker2d | max | G | 3/3 | 97.28 (91.78 to 100.04) | 42 | 0 | +0.00 |
| Walker2d | max | H | 3/3 | 45.14 (0.03 to 99.84) | 31 | 0 | +0.00 |
| Humanoid | 50 | C | 3/3 | 97.85 (92.96 to 100.35) | 35 | 0 | — |
| Humanoid | 50 | D | 3/3 | 34.47 (17.16 to 60.97) | 2 | 0 | — |
| Humanoid | 50 | E | 3/3 | 99.45 (98.15 to 100.11) | 23 | 0 | — |
| Humanoid | 50 | F | 3/3 | 18.72 (2.55 to 50.43) | 6 | 0 | — |
| Humanoid | 50 | G | 3/3 | 100.15 (100.07 to 100.26) | 44 | 0 | +0.00 |
| Humanoid | 50 | H | 3/3 | 98.98 (98.39 to 100.14) | 22 | 0 | +0.00 |
| Humanoid | 80 | C | 3/3 | 99.64 (99.03 to 100.37) | 27 | 0 | — |
| Humanoid | 80 | D | 3/3 | 29.21 (4.30 to 60.95) | 3 | 0 | — |
| Humanoid | 80 | E | 3/3 | 99.52 (98.62 to 100.22) | 17 | 0 | — |
| Humanoid | 80 | F | 3/3 | 24.10 (5.80 to 57.37) | 6 | 0 | — |
| Humanoid | 80 | G | 3/3 | 100.23 (100.07 to 100.36) | 22 | 0 | +0.00 |
| Humanoid | 80 | H | 3/3 | 100.17 (100.04 to 100.38) | 18 | 0 | +0.00 |
| Humanoid | max | C | 3/3 | 100.06 (99.67 to 100.34) | 37 | 0 | — |
| Humanoid | max | D | 3/3 | 20.11 (4.16 to 49.23) | 6 | 0 | — |
| Humanoid | max | E | 3/3 | 99.74 (98.79 to 100.37) | 25 | 0 | — |
| Humanoid | max | F | 3/3 | 6.62 (4.68 to 8.61) | 7 | 0 | — |
| Humanoid | max | G | 3/3 | 99.30 (97.33 to 100.36) | 43 | 0 | +0.00 |
| Humanoid | max | H | 3/3 | 100.05 (100.00 to 100.13) | 27 | 0 | +0.00 |
| Hardcore | 50 | C | 3/3 | 16.61 (-23.97 to 66.69) | 25 | 0 | — |
| Hardcore | 50 | D | 3/3 | -30.22 (-44.00 to -4.92) | 2 | 0 | — |
| Hardcore | 50 | E | 3/3 | 105.78 (98.39 to 110.93) | 23 | 0 | — |
| Hardcore | 50 | F | 3/3 | -19.35 (-53.32 to -2.28) | 7 | 0 | — |
| Hardcore | 50 | G | 3/3 | -9.62 (-29.00 to 22.93) | 20 | 0 | +0.00 |
| Hardcore | 50 | H | 3/3 | 70.58 (-12.75 to 116.77) | 29 | 0 | +0.00 |
| Hardcore | 80 | C | 3/3 | 107.37 (104.01 to 112.46) | 7 | 0 | — |
| Hardcore | 80 | D | 3/3 | -33.02 (-54.30 to -0.22) | 2 | 0 | — |
| Hardcore | 80 | E | 3/3 | 114.59 (104.76 to 125.35) | 6 | 0 | — |
| Hardcore | 80 | F | 3/3 | -25.37 (-53.81 to -2.83) | 7 | 0 | — |
| Hardcore | 80 | G | 3/3 | 114.75 (108.51 to 120.82) | 6 | 0 | +0.00 |
| Hardcore | 80 | H | 3/3 | 119.30 (114.84 to 123.69) | 6 | 0 | +0.00 |
| Hardcore | max | C | 3/3 | 112.04 (107.12 to 114.50) | 14 | 0 | — |
| Hardcore | max | D | 3/3 | -43.99 (-53.91 to -29.47) | 4 | 0 | — |
| Hardcore | max | E | 3/3 | 81.67 (32.71 to 112.86) | 24 | 0 | — |
| Hardcore | max | F | 3/3 | -43.89 (-47.07 to -42.12) | 11 | 0 | — |
| Hardcore | max | G | 3/3 | 110.48 (102.42 to 114.50) | 12 | 0 | +0.00 |
| Hardcore | max | H | 3/3 | 67.17 (-0.00 to 107.32) | 22 | 0 | +0.00 |

## Maximum compression

- HalfCheetah had 12/18 passing attempts. HalfCheetah-max-H2 retained 102.44% with 18,444 parameters.
- Hopper had 7/18 passing attempts. Hopper-max-G1 retained 100.80% with 55,595 parameters.
- Walker2d had 6/18 passing attempts. Walker2d-max-H3 retained 99.84% with 57,477 parameters.
- Humanoid had 12/18 passing attempts. Humanoid-max-G3 retained 97.33% with 46,250 parameters.
- Hardcore had 10/18 passing attempts. Hardcore-max-E3 retained 112.86% with 76,215 parameters.

## Permission contrasts

Differences in mean return retained, in percentage points.

| Task | Band | EC | FD | HG | GD | HF | GC | HE |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| HalfCheetah | 50 | +0.24 | -0.91 | +0.42 | +102.74 | +104.07 | -0.42 | -0.24 |
| HalfCheetah | 80 | +0.47 | -4.80 | +0.49 | +103.20 | +108.48 | +0.51 | +0.53 |
| Hopper | 50 | +14.49 | -0.68 | +11.33 | -8.60 | +3.41 | +5.95 | +2.79 |
| Hopper | 80 | +3.20 | -1.49 | -0.29 | +73.64 | +74.84 | +3.49 | +0.00 |
| Walker2d | 50 | +4.96 | -0.12 | -0.06 | -14.57 | -14.52 | -2.76 | -7.78 |
| Walker2d | 80 | +27.02 | -0.52 | +31.06 | +53.85 | +85.44 | -3.99 | +0.05 |
| Humanoid | 50 | +1.60 | -15.75 | -1.17 | +65.68 | +80.26 | +2.30 | -0.46 |
| Humanoid | 80 | -0.12 | -5.11 | -0.05 | +71.02 | +76.07 | +0.59 | +0.65 |
| Hardcore | 50 | +89.17 | +10.87 | +80.21 | +20.60 | +89.94 | -26.23 | -35.20 |
| Hardcore | 80 | +7.22 | +7.65 | +4.55 | +147.77 | +144.67 | +7.37 | +4.71 |

Each two-letter contrast subtracts the second condition from the first. See [individual results](attempts.csv), [cell summaries](cells.csv) and [free-width ranking](max-ranking.csv).

![frontier](frontier.png)

![commands](commands.png)

![command-size](command-size.png)

![edits](edits.png)

![widths](widths.png)

![controls](controls.png)
