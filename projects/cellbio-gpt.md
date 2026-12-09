# CellBio-GPT: a language model built from scratch, refereed by physics

University of Vermont, 2026 · **Role: sole developer** (corpus, tokenizer, model, every training stage, evaluation, demo)

**Code:** [github.com/drnamlabs-gif/cellbio-gpt](https://github.com/drnamlabs-gif/cellbio-gpt) · **Live demo:** [drnamlabs.com/cellbio](https://drnamlabs.com/cellbio/)

[← back to all projects](../README.md)

## The problem

Language models trained on papers learn how papers sound, and in biology nothing tells them when a number is wrong.
Bioelectricity is an exception: a tissue simulator (BETSE) can compute the right answer. This project uses the simulator
both as the reward for training and as the author of the exams.

## What I built, in plain PyTorch on one GPU

| Stage | What it does |
| --- | --- |
| Corpus | 3.2M PubMed abstracts on cell and tissue biology, 0.99B tokens |
| Tokenizer | BPE, 16k vocabulary, written from scratch |
| Model | 10-layer GPT, 40.5M parameters, RoPE, RMSNorm, SwiGLU, KV cache |
| Pretraining, SFT | One epoch of pretraining; SFT on 97.5k tasks mined from the corpus |
| DPO, GRPO | Preference optimization, then RL with the simulator as the verifier |
| Retrieval | SQLite FTS5 index over all abstracts; the model quotes PMIDs |
| Demo | Web app that sends each prediction to the real simulator |

## Results

On an exam of 20 sealed batches (1,146 problems), fixed and hashed before any model saw it, zero-shot:

| System | Mean reward |
| --- | --- |
| **40M model, trained on random points** | **0.772** |
| Constant predictor (floor) | 0.708 |
| Hosted frontier model as an agent | 0.602 |
| Best open model (gpt-oss 20B) | 0.511 |

With five worked examples in the prompt the large hosted models move ahead (0.852), so the small model wins on what it
holds in its weights, not on in-context learning. A second finding mattered more: the same model trained on a regular
grid memorized a lookup table (17 distinct answers on 234 problems) and fell below the floor; moving the same 150
simulations to random positions lifted it from 0.539 to 0.777. Where the training data sits mattered more than the method.
