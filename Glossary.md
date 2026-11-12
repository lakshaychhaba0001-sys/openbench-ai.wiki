# Glossary

Terms you'll see in OpenBench reports, in plain language.

| Term | Meaning |
| --- | --- |
| **Paired comparison** | Comparing two models on the *same* questions, question by question, instead of comparing their overall averages. It removes most of the noise that comes from some questions simply being harder. |
| **Confidence interval (CI)** | A range of plausible values for the true difference. A 95% CI that excludes 0 means the data are hard to explain without a real difference. |
| **Bootstrap** | Estimating uncertainty by resampling the questions many times. OpenBench uses percentile bootstrap intervals with a fixed, recorded seed. |
| **p-value** | How surprising the observed difference would be if the models were truly equal. Small means surprising. It is not the probability that a model is better. |
| **McNemar test** | An exact test for binary scores. It looks only at questions where exactly one model was right. |
| **Sign-flip (permutation) test** | A test for paired differences that randomly flips their signs to see how unusual the observed total is. |
| **Multiple-comparison correction (Holm, BH)** | When you test many metrics or model pairs, some look significant by chance. Holm controls the chance of any false positive; Benjamini–Hochberg (BH) controls the share of false positives. |
| **Effect size** | How big the difference is, as opposed to whether it is statistically detectable. |
| **Equivalence test (TOST)** | Tests whether a difference is *smaller than a margin you chose in advance*. It is the only way to support "these models perform the same". |
| **Repeat group** | Several runs of the same model and settings (`grp_...`), one per repetition, used to measure run-to-run variability. |
| **Within-item variability** | How much a model's score on the *same* question changes between runs. |
| **Lineage / provenance** | The record of where a result came from: inputs and their SHA-256 hashes, seeds, settings and software version. |
| **Cohen's κ / Fleiss' κ** | Agreement between human raters, corrected for agreement expected by chance. Cohen's κ is for pairs of raters; Fleiss' κ is for groups. |
| **Position bias** | Raters (or LLM judges) favouring whichever answer is shown first. OpenBench randomises display order and reports this. |
