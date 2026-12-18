# lora-leace-entanglement

Links and instructions for "Measuring Cross-Lingual Entanglement Under LoRA Continued Pretraining via Concept Erasure" by Nicholas Nevan Kurniawan and Meiliana (Bina Nusantara University).

This repository contains only this README. All notebooks, datasets, and results are hosted on Kaggle and linked below.

## About the study

Language models pretrained mostly on English tend to process other languages through English-like internal representations. We test whether LoRA continued pretraining on Indonesian reduces this English-centrism.

We adapt Llama 3.2 1B, Qwen2.5 1.5B, and BLOOM 1b1 on the same Indonesian documents (rank-256 LoRA, 3 seeds per model). Before and after adaptation, we erase English from the residual stream with LEACE at every layer and measure how much Indonesian Bits-Per-Byte (BPB) gets worse. A smaller increase after adaptation means less English-centrism. Because adaptation shifts activation statistics, post-adaptation erasure is run with frozen, recentered, and fresh erasers.

## Pipeline

Run the notebooks in order. Each step saves its output as a Kaggle dataset, which is attached as input to the later steps.

| Step | Notebook | What it does | Attach as input | Saves as |
|---|---|---|---|---|
| 1 | [01_corpus](https://www.kaggle.com/code/nnkurniawan/01-corpus) | Builds the Indonesian FineWeb2 corpus, removes FLORES+ overlap, and tokenizes the same documents for each model | none | [lora-corpus-v2](https://www.kaggle.com/datasets/nnkurniawan/lora-corpus-v2) |
| 2 | [02_leace_base](https://www.kaggle.com/code/nnkurniawan/02-leace-base) | Writes `measure_core.py`, fits English erasers on the base models, and records pre-LoRA damage | none | [leace-base-v2](https://www.kaggle.com/datasets/nnkurniawan/leace-base-v2) |
| 3 | [03_train](https://www.kaggle.com/code/nnkurniawan/03-train) | Trains the 9 LoRA adapters (3 models, 3 seeds) | lora-corpus-v2 | [lora-adapters-v2](https://www.kaggle.com/datasets/nnkurniawan/lora-adapters-v2) |
| 4 | [04_evaluate](https://www.kaggle.com/code/nnkurniawan/04-evaluate-ipynb) | Merges each adapter and measures post-LoRA damage under frozen, recentered, and fresh erasers | leace-base-v2, lora-adapters-v2 | [leace-eval-v2](https://www.kaggle.com/datasets/nnkurniawan/leace-eval-v2) |
| 5 | [05_analysis](https://www.kaggle.com/code/nnkurniawan/05-analysis-ipynb) | Builds the paper tables and Figure 1 | all four datasets | output tab (`paper_outputs`) |

Hardware: steps 1 and 5 run on CPU, step 2 on one T4, steps 3 and 4 on two T4s.

## Checking the numbers without rerunning

Open the output tab of `05_analysis`. The files in `paper_outputs` map to the paper as follows.

| Paper | File |
|---|---|
| Table I | `setup.csv` |
| Table II | `coherence.csv` |
| Table III | `erasure_results.csv` (Erased BPB is the unablated BPB in `coherence.csv` plus damage) |
| Mean-shift shares in Section IV-B (42% and 46%) | derived from Table III, see the MEAN-SHIFT DIAGNOSTIC section of `paper_numbers.txt` |
| Layer counts (16 of 16 and 28 of 28) | `layer_robustness.csv` |
| Figure 1 | `fig1_per_layer_bpb.png`, `per_layer.csv` |
| All of the above in one file | `paper_numbers.txt` |

In `erasure_results.csv`, `bpb_pre` and `bpb_post` are the damage (ΔBPB) before and after adaptation, and `bpb_closure` is the damage reduction.

## Reproducing from scratch

1. Save a Hugging Face token as the Kaggle secret `HF_TOKEN` and accept the Llama 3.2 license on Hugging Face.
2. Copy each notebook, attach the input datasets listed above, and update the `/kaggle/input/datasets/nnkurniawan/...` paths if you use your own account.
3. Steps 3 and 4 were run in several sessions. Edit `TRAIN_TARGETS` and `EVAL_TARGETS` to choose which adapters each session handles, and merge the outputs into one dataset before the next step. All three models and seeds 1 to 3 are required.
4. `measure_core.py` is written by step 2 and shipped inside `leace-base-v2`, so steps 2 and 4 use identical measurement code.

A full rerun takes roughly 85 T4 GPU-hours, mostly training (about 50) and evaluation (about 30). Full settings are in Section III of the paper and at the top of each notebook.

## Data sources

- FineWeb2 (Indonesian): https://huggingface.co/datasets/HuggingFaceFW/fineweb-2
- FLORES+: https://huggingface.co/datasets/openlanguagedata/flores_plus
- Base models: `meta-llama/Llama-3.2-1B`, `Qwen/Qwen2.5-1.5B`, `bigscience/bloom-1b1`

## Citation

Citation details will be added after publication.

## Contact

Nicholas Nevan Kurniawan, nicholas.kurniawan003@binus.ac.id
