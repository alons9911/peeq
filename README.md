# PEEQ: Privately Explaining Query Differences

Code, experiments and full version of the paper **"PEEQ: Privately Explaining Query Differences"**
(Alon Silberstein, Amir Gilad and Yuval Moskovitch).
The full version of the paper, with the appendix, is [`full_version.pdf`](full_version.pdf).

PEEQ explains, under differential privacy, how the output of an aggregate query changes when its selection
predicate is refined, or how two groups differ. Given two queries `Q1` and `Q2` over a private database, it releases
noisy histograms of their outputs on views and attributes that it selects privately, in two stages: a view stage that
retains the views that are representative and cover the outputs (Algorithm 1), and an explanation stage that selects
`k` candidates of those views by a smoothed difference measure with a diversity discount (Algorithm 2).

## Quick start

```
pip install -e ".[test]"                                  # Python >= 3.10: numpy, pandas, matplotlib, pyyaml (+ pytest)
python -m pqde data adult acsincome tax compas law meps   # download the six datasets into data/raw/
python -m pytest -q                                       # unit tests
python -m pqde explain A2 --epsilon 1 --seed 0            # one private release of the running example (A1 in the paper)
```

`results_all/` holds every result of the paper, so all its figures, tables and numbers can be redrawn without running
an experiment (see [Reproducing the paper](#reproducing-the-paper)).

## Repository layout

```
configs/          datasets.yaml (public schema and bins) · pairs.yaml (query pairs) · experiments*.yaml (defaults and grids)
src/pqde/         the library: measures, statistics cache, mechanisms, Algorithms 1-2, baselines, experiments, figures, tables
scripts/          rescoring, numbers and tables of the paper, figure drawing, sharded running-time runs
tests/            unit tests
results_all/      the results of all 70 pairs: raw runs in <exp>/raw/, rescored quality metrics in rescored/ (see its README)
full_version.pdf  the paper with the appendix
```

## Datasets and query pairs

| Dataset | N | Refinements | Contrasts | Data |
|---|---:|---:|---:|---|
| Adult | 48,842 | 7 | 5 | UCI census extract (train + test) |
| ACSIncome | 1,664,500 | 10 | 15 | folktables ACSIncome as distributed with Erica (Li et al., PVLDB 2023) |
| Tax | 200,000 | 4 | 3 | Tax benchmark of the data-cleaning literature (clean file of Raha) |
| COMPAS | 11,757 | 5 | 4 | ProPublica COMPAS scores |
| Law Students | 21,791 | 5 | 3 | LSAC bar-passage study |
| MEPS | 35,427 | 5 | 4 | 2015 Medical Expenditure Panel Survey |

`python -m pqde data` downloads each dataset from its public source (`src/pqde/data/sources.py`). The public schema of
every dataset (view, explanation and reference attributes, and the bins of the numeric attributes) is in
`configs/datasets.yaml`, together with the attributes that a contrast excludes with its grouping attribute.

The 70 pairs are in `configs/pairs.yaml`: the 36 refinements are listed in `configs/experiments.yaml` and the 34
contrasts in `configs/experiments_contrast.yaml` (Tables 5 and 6 of the full version). The pair IDs in the code differ
from those of the paper, where each case study is pair 1 of its dataset: `pqde.paper_tables.display_ids()` maps them
(for instance, `A2` is A1 in the paper, `ACS_Q1C1` is S1, `CO1` is C1 and the contrast `XS1` is SX1).
`python -m pqde pairs <id>` prints the sizes of a pair's outputs and how its constraint is met.

## Methods

| Paper | Code | What it is |
|---|---|---|
| PEEQ | `PRIV_EXPL` | Algorithms 1 and 2 |
| BatchPEEQ | `OPT_PRIV_EXPL` | PEEQ with the statistics of all views on the same attributes computed in one pass; identical releases |
| NonPrivPEEQ | `B1` | both stages of PEEQ without noise |
| NonPrivOpt | `OPT` | the `k` candidates of all views with the largest `F_λ`, computed exactly by greedy selection |
| SingleStage | `SINGLE_STAGE` | Algorithm 2 over the candidates of all views, without a view stage |
| Random | `RANDOM` | `k` candidates drawn uniformly at random |
| ExhPEEQ | `EXH_TOPTAU` | the view stage of NonPrivPEEQ, then an exhaustive search over the retained views |
| ExhTopK | `EXH_ALL` | an exhaustive search over the `k` best candidates of each attribute of all views |
| ExhAll | `EXH_NAIVE` | an exhaustive search over every candidate of every view |

The implementation follows the paper: `src/pqde/measures.py` (`HD_γ`, `Rep_γR`, `Cov`, `Use`, `Div`, `F_λ`),
`src/pqde/stats.py` (the statistics cache), `src/pqde/mechanisms.py` (the Laplace, exponential and one-shot top-τ
mechanisms), `src/pqde/algorithm.py` (Algorithms 1 and 2), and `src/pqde/baselines.py` and `src/pqde/runner.py`
(the other methods).

## Parameters

Every experiment starts from the `defaults` of `configs/experiments.yaml` and changes only the parameter it studies:
the whole dataset and every public view, `k = 5`, `λ = 0.5`, `ε = 1` split equally between view selection,
explanation selection and histogram release, `τ = min(3k, |P|)`, `γ = 2 ln(τ|Attrs|) k / ε_S` and `γ_R = N/100`.
Each accuracy point averages 40 private releases per pair. Each running-time point is run 10 times per pair, all
methods of a run on one machine, with a limit of 30 minutes per run. All randomness is seeded.

The quality metrics of the paper (ApproxRatio against NonPrivOpt and attribute@k) score every release with `F_λ` at
the pair's default `γ`; `scripts/rescore_bruteforce.py` computes them from the selections stored in the raw runs.

## Reproducing the paper

From `results_all/`, with no new run (figure and table numbers as in the full version):

| Paper | Command | Output |
|---|---|---|
| Figures 5-12 | `scripts/draw_chapter_figures.sh quality view_stage runtime_grid attrs params split alpha` | `figures/` |
| Figure 2 | `scripts/draw_chapter_figures.sh candidates` | `figures/candidates.pdf` |
| Figures 4 and 13 (case studies) | `PYTHONPATH=src python -c "from pqde import paper_figures as F; F.fig_cases_top2(); F.fig_cases()"` | `figures/cases*.pdf` |
| Table 3 | `python scripts/quality_main_rows.py` | printed LaTeX rows |
| Table 7 | `python scripts/quality_all_table.py value tables/quality_all_table.tex group` | `tables/` |
| Tables 4-6 (attributes and pairs) | `python -m pqde.paper_tables` | `tables/` |
| Numbers of Section 5 | `python scripts/chapter_numbers.py`, `python scripts/runtime_numbers.py`, `python scripts/text_numbers_all70.py`, `python scripts/alpha_summary.py` | printed |

To rerun an experiment, `python -m pqde run <exp> [--pairs <id> ...] [--config <yaml>]` writes one row per run to
`results/<exp>/raw/*.csv`, including the released selections (`--quick` runs it with few trials). The experiments are
E1 (case studies), E2 (privacy budget), E3 (view stage and budget split), E4 and E5 (running time), E6 (γ), E7
(number of explanation attributes) and E8 (the optimum, competitors, a fixed γ, τ, λ and α). The refinements use
`configs/experiments.yaml`, the contrasts `configs/experiments_contrast.yaml`, the α sweep
`configs/experiments_alpha.yaml` and the supplementary running time of ExhPEEQ `configs/experiments_toptau.yaml`.
Then `scripts/rescore_bruteforce.py` and `scripts/e8_view_profile.py` score the runs, and the scripts above read
them with `CN_BASE=results`, `QA_BASE=results`, `ACC=results RT_BASE=results` or a `results` argument.

The running-time experiments take several days on one machine, so we ran them in shards of independent jobs, each
one experiment on one pair, so that all methods of a run share a machine: `scripts/plan_runtime_shards.py` writes the
job lists, `scripts/run_shard.sh <name>` runs a shard, and `scripts/merge_shards.py` merges the outputs into one
results directory.

## Tests

`python -m pytest -q` runs the unit tests: the measures and the statistics cache against direct computations, the
mechanisms, Algorithms 1 and 2, the empirical checks of the sensitivity bounds of the two stages, and the identity of
the releases of PEEQ and BatchPEEQ. Some tests need the downloaded datasets.

## License

MIT (see [`LICENSE`](LICENSE)).
