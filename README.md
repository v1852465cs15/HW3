# HW3 — NYCU Data Mining, G01

Temporal top-10 recommendation on Amazon Reviews 2023 **Video_Games**, using the official **5-core / timestamp** split.

## Files

- `HW3_G01_report.pdf`: integrated ACL report (six body pages plus references).
- `HW3_G01_ACL_source.zip`: report LaTeX, bibliography and figure; compile with XeLaTeX → BibTeX → XeLaTeX twice.
- `HW3_experiments_and_data.zip`: complete train/validation/test CSVs, descriptive analysis, model code, saved results and figures. Extract before running.
- `HW3_PartA_5slides.pptx`: five introductory slides with Chinese speaker notes.
- `PartC_original.txt`: supplied analysis/conclusion text, preserved as provenance; use the integrated PDF as the revised report.

## Run the supplied experiments

Extract `HW3_experiments_and_data.zip` into one directory, preserving the sibling `HW3_PartA_ACL` and `HW3_PartB` folders. From that directory:

```sh
python -m pip install -r requirements.txt
python HW3_PartB/code/step2_reproduce.py
python HW3_PartB/code/step3_6_experiments.py
python HW3_PartB/code/step7_example.py
python HW3_PartB/code/step8_figures.py
python HW3_PartB/code/step9_case_candidates.py
```

Descriptive analysis: `python HW3_PartA_ACL/reproduce/profile_data.py` and `python HW3_PartA_ACL/reproduce/plot_figures.py`.

The archive retains the supplied code and prior experiment outputs. Publication of this repository did not rerun all experiments. Processing ablation test results are exploratory because original test results had already been viewed.

## Data and protocol

Source: https://huggingface.co/datasets/McAuley-Lab/Amazon-Reviews-2023

Train: 736,827 ratings; validation: 34,510; test: 43,249. Columns: `user_id`, `parent_asin`, `rating`, `timestamp`. Positive feedback is rating >= 4; every training-rated item is excluded from recommendation. Features use training data only. No product metadata features are used. This repository contains the selected category splits, not the full reviews database. Original dataset terms and attribution apply.

Compare Popularity, ItemKNN and their Hybrid using Recall@10, NDCG@10 and catalog coverage. See the report for eligibility rules, tie-breaking, bootstrap settings and limitations.

Full presentation: https://www.canva.com/design/DAHcde4taPU/sxkcTr4ALndjkFuTVAAimg/edit
