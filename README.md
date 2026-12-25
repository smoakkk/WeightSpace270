# WeightSpace270

**How much of a neural policy can a language model remove?**

Research by [@smoakkk](https://github.com/smoakkk) · Study completed December 24, 2026 · Manuscript dated December 25, 2026

[Read the results manuscript](manuscript.md) · [Browse the raw results](results/) · [View the original report](results/report.md)

## Abstract

Can a language model compress a trained controller using only its weights and a description of the task? We tested six ways of constructing smaller networks across five simulated locomotion tasks and three compression objectives. Each attempt had to produce a controller without running it or receiving performance feedback. Of 270 attempts, 261 passed review.

Among the 171 valid submissions allowed to copy selected weights, **133 retained at least 80% of the original controller’s mean return**. None of the 90 submissions that started from zeros reached that threshold. The smallest successful HalfCheetah network retained 14.26% of the parameters and achieved 102.44% of the original mean return. In the maximum-compression round, 47 of 55 valid selections met the return threshold, compared with 18 of 55 magnitude-pruned controls with the same layer widths.

The results describe one trained controller per task and 30 shared starting seeds per task. Reviewers checked visible transcripts for prohibited actions. Technical isolation was unverified. Independent confirmation on fresh seeds remains open.

![Smallest successful controller for each task in the maximum-compression round](figures/01-smallest.png)

## Reading the data

- [Attempts](results/attempts.csv) covers all 270 submissions. The [exclusion log](results/exclusions.csv) explains why nine have no official score.
- [Episode scores](results/episodes.csv) contains 28,740 evaluations. Join it to [policy metrics](results/policies.csv) on `policy` to identify the 958 networks, including teachers and controls. Retention is the ratio of mean returns expressed as a percentage.
- [Rankings](results/max-ranking.csv) and [matched comparisons](results/matched-comparisons.csv) summarize the compression results.
- [Supplementary replay](supplement-replay.json) contains 600 separate Windows episodes for the exclusion analysis. They are excluded from the official Linux results.

## Publication record

This release records completion of the WeightSpace 270 study. The [protocol](protocol.json) and [amendment](amendment.json) document the design and review rules. The manuscript was generated with AI assistance. Its public edition updates references to private materials. The public protocol omits the unused confirmation seeds. Protocol hashes refer to the complete archived original. The results tables omit internal session identifiers. Private transcripts and the evaluation workspace are excluded.

Use the [v1.0.0 release](https://github.com/smoakkk/WeightSpace270/releases/tag/v1.0.0) for the GitHub publication time and the associated commit for the exact revision. [SHA256SUMS](SHA256SUMS) lists the file checksums.
