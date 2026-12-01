# results_all

Every result of the paper: the 36 query refinements and the 34 contrasts between groups (70 pairs), as raw rows
of the experiments (`<exp>/raw/`) and as the rescored quality metrics (`rescored/`, written by
`scripts/rescore_bruteforce.py` and `scripts/quality_all_methods.py`). Every CSV with pairs has a column `kind`
(refinement or contrast). The running-time experiments were run in shards (`scripts/run_shard.sh`) and merged
(`scripts/merge_shards.py`); `e8/view_profile.csv` is written by `scripts/e8_view_profile.py`.

| file | rows | refinement pairs | contrast pairs |
|---|---|---|---|
| e2/raw/baselines.csv | 700 | 36 | 34 |
| e2/raw/trials.csv | 22400 | 36 | 34 |
| e3/raw/budget_split.csv | 14000 | 36 | 34 |
| e3/raw/view_stage.csv | 19600 | 36 | 34 |
| e3/view_stage_summary.csv | 490 | - | - |
| e4/raw/runtime.csv | 223677 | 36 | 34 |
| e5/raw/b2_growth.csv | 4330 | 36 | 34 |
| e5/raw/default_point.csv | 5470 | 36 | 34 |
| e5/raw/identity.csv | 70 | 36 | 34 |
| e5/raw/routes.csv | 2100 | 36 | 34 |
| e6/raw/baselines.csv | 700 | 36 | 34 |
| e6/raw/trials.csv | 22400 | 36 | 34 |
| e7/raw/runtime.csv | 54930 | 36 | 34 |
| e7/raw/runtime_k7.csv | 36922 | 36 | 34 |
| e7/raw/trials.csv | 28720 | 36 | 34 |
| e7/raw/trials_fixed_gamma.csv | 15600 | 36 | 0 |
| e8/raw/alpha.csv | 16800 | 36 | 34 |
| e8/raw/competitors.csv | 44800 | 36 | 34 |
| e8/raw/fixed_gamma.csv | 22400 | 36 | 34 |
| e8/raw/lambda.csv | 14000 | 36 | 34 |
| e8/raw/optimum.csv | 70 | 36 | 34 |
| e8/raw/tau.csv | 25640 | 36 | 34 |
| e8/view_profile.csv | 372 | - | - |
| rescored/bf.csv | 70 | 36 | 34 |
| rescored/chance.csv | 70 | 36 | 34 |
| rescored/coverage_tau.csv | 641 | 36 | 34 |
| rescored/e2.csv | 22400 | 36 | 34 |
| rescored/e2_b1.csv | 560 | 36 | 34 |
| rescored/e3.csv | 14000 | 36 | 34 |
| rescored/e6.csv | 22400 | 36 | 34 |
| rescored/e6_b1.csv | 560 | 36 | 34 |
| rescored/e7.csv | 28720 | 36 | 34 |
| rescored/e7g.csv | 15600 | 36 | 0 |
| rescored/e8_alpha.csv | 16800 | 36 | 34 |
| rescored/e8_competitors.csv | 44800 | 36 | 34 |
| rescored/e8_fixed_gamma.csv | 22400 | 36 | 34 |
| rescored/e8_lambda.csv | 14000 | 36 | 34 |
| rescored/e8_tau.csv | 25640 | 36 | 34 |
| rescored/quality_all.csv | 70 | 36 | 34 |
| rescored/review_numbers.csv | 70 | 36 | 34 |

e1/: 58 pair directories with the report of the first release of each pair (case studies).
