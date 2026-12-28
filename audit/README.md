# Illustrative benchmark audit

This directory contains the empirical audit reported in *A Benchmark for
Benchmarks*. It is deliberately small. Its purpose is to show what a
measurement-centered audit reveals, not to rank benchmarks or estimate a
precise failure rate for all machine-learning benchmarks.

## Population and sample

The frame begins with every dataset listed directly under **Text
Classification** in the final public Papers with Code evaluation-table
snapshot, retrieved July 28, 2025. The frozen source is
`pwc-archive/evaluation-tables@7dd607a42427a2c27fcedc689a7415df58788c50`.
The linked dataset metadata comes from
`pwc-archive/datasets@994583626a421babe1288db5d8ea6e34c00bd9fa`.

An entry is eligible when:

1. the frozen leaderboard contains at least one reported result;
2. the linked archive record identifies English as an input language;
3. the evaluated output is a discrete label for one or more text inputs;
4. a canonical dataset and evaluation protocol can be identified; and
5. the entry is not a duplicate alias of another benchmark family.

The unit is a benchmark family, not a repository mirror or an individual
model-result row. `frame.csv` records all 101 candidates and every exclusion.
The screen left 25 eligible families.

Eligible families were divided by the number of result rows in the frozen
leaderboard: low activity (one row), middle activity (two to four rows), and
high activity (five or more rows). Within each stratum, the order was randomly
permuted with seed `20260817`. The first four eligible families in each order
were selected. One provisionally eligible entry, Twitter Sentiment Analysis,
was removed before outcome coding because its linked paper evaluated IMDB and
SRAA and did not identify a Twitter dataset or protocol. The next low-activity
family in the frozen draw order, RTE, replaced it.

To reproduce the stored ranks, start in frame order and include entry 38
in the provisional low group. Use a single Python `random.Random(20260817)`
instance to shuffle high, low, then middle. Drop entry 38 and renumber the
low group. Its first five provisional entries are 96, 56, 9, 38, and 55.

The resulting sample has twelve benchmark families. Inclusion probabilities
and inverse-probability weights are recorded in `frame.csv`. Because the sample
is small and coding is currently by one reviewer, the manuscript reports an
evidence profile and case studies rather than weighted population estimates.
Independent recoding should precede population-prevalence claims.

## Coding rule

The audit asks what the benchmark's primary paper, official data page, and
evaluation documentation establish. It does not infer undocumented practices.
The target-population, source-frame, content-blueprint, and dependability
criteria jointly show whether a reader can recover the benchmark's reference
sets: the cases, forms, runs, tasks, or settings for which the score is meant to
supply evidence.
The ratings are:

- `yes`: the available evidence satisfies the criterion;
- `partial`: some evidence is present, but a material part is missing;
- `no`: the source explicitly says the criterion was not satisfied;
- `not_found`: the criterion was not found in the reviewed sources; and
- `not_applicable`: the criterion does not apply to the benchmark.

`not_found` is not evidence that an activity never occurred. It means that a
reader could not recover it from the reviewed record.

## Criteria

| ID | Question |
|---|---|
| `claim_population` | Is the target population for the score stated? |
| `claim_construct` | Is the outcome or construct, including its categories, defined? |
| `claim_use` | Is the intended interpretation or use of the score stated? |
| `claim_metric` | Is the metric justified by the intended use, class distribution, or error costs? |
| `coverage_frame` | Are the source frame, selection rule, and evaluation split documented? |
| `coverage_blueprint` | Is content coverage organized by named facets or requirements? |
| `labels_process` | Are label sources, instructions, or construction rules documented? |
| `labels_reliability` | Is label repeatability or inter-rater agreement assessed? |
| `labels_validity` | Is there evidence that labels represent the intended construct? |
| `designed_cases` | Are cases deliberately designed or stratified to test named requirements? |
| `designed_pairs` | Are controlled pairs linked to an expected invariant or directional response? |
| `dependability` | Is score variation examined across relevant samples, items, tasks, raters, runs, or settings? |
| `governance` | Are provenance and relevant license, privacy, consent, or ethics conditions documented? |
| `duplicates` | Are duplicates, related entities, or train--test dependence examined or controlled? |

The criteria are reported separately. They are not added into a quality score.

## Reading the original ratings

The ratings preserve the single reviewer's judgments. Corrections to evidence
notes do not constitute an independent recoding. In particular, the six
partial and six `not_found` metric ratings do not count explicit reasons.

For a sensitivity check, count a rationale when a source explicitly links the
choice of measure to intended use, class distribution, or error costs. Count a
reason for only one component or subtask as partial. A metric name or a class
distribution alone supplies no rationale. Under this reading:

- [GLUE, Section 3.2](https://arxiv.org/pdf/1804.07461#page=3) explains why
  MRPC reports accuracy and F1 given its class imbalance. The original
  `not_found` rating cites the earlier corpus paper.
- [ADE, Results](https://doi.org/10.1186/2041-1480-3-15) explains which
  class to score. Whether that also explains the choice of F-score is a
  separate judgment. [LoT-insts, Section 4](https://arxiv.org/pdf/2302.09509)
  explains its open-set curve but calls the closed-set metrics standard.
- [MuLD, p. 6](https://aclanthology.org/2022.lrec-1.392.pdf#page=6)
  names F1. The BANKING77 and CLAUDETTE notes give context without an
  explicit reason for the measure. The cited ThreatGram101 paper describes
  class balance but the source check did not recover weighted F1 there.

Applying that rule to the recorded evidence plus GLUE gives one full, two
partial and nine missing rationales. Counting ADE as full gives two, one
and nine. Neither calculation replaces independent coding. For source
coverage, the [ThreatGram101 paper](https://kamalravi.com/assets/pdf/2024_SIMBig.pdf#page=10)
gives a threshold in replies and describes the channels. Its original
full rating should also be revisited because the cited description does
not identify an evaluation split.

## Files

- `frame.csv`: complete candidate frame, screening decisions, and random draw.
- `ratings.csv`: one row per sampled family and criterion, with the source and
  evidence locator used for the rating.
- `analyze.py`: validates both files and generates the LaTeX evidence profile
  used by the manuscript.

Run `python3 audit/analyze.py`. Generated files are written under `build/` and
are not committed.
