# LLMs trained on their own output

University of Vermont, 2026 · **Role: sole author** (theory, experiments, code)

[← back to all projects](../README.md)

## The problem

More and more of the text models train on was written by earlier models. What does a lineage of models lose, can it be
predicted in advance, and what has to be paid to stop it?

## Sub-projects

### [rogers-model-collapse](https://github.com/drnamlabs-gif/rogers-model-collapse): model collapse as Rogers' paradox

- Trained lineages of language models on their own output: word-trigram models, a character-level transformer, and a
  pretrained OPT-125m fine-tuned on its own text (wikitext-2), in fixed and changing worlds.
- A transmission chain with one parameter, fitted to fully synthetic training only, predicts how much rare knowledge
  a lineage keeps under other mixtures of fresh data.
- When the world changes, the fraction of fresh data a lineage needs rises with the rate of change. Synthetic-data
  filters that keep plausible text act as conformist copying and speed up collapse.
- *Who Pays for the Knowledge Models Copy?* [arXiv:2611.06022](https://arxiv.org/abs/2611.06022), under review at TMLR.

### [self-referential-attention](https://github.com/drnamlabs-gif/self-referential-attention): attention that rewrites its own memory

One retrieval step of a modern Hopfield network is transformer attention. When the memory overwrites its stored
patterns with its own retrievals, basins merge until one minimum near the data mean is left, in a spin-glass model,
on MNIST and in real BERT attention heads. Under review at Cognitive Neurodynamics.

### A PAC theory of post-training

When can post-training with reinforcement learning succeed, when do its gains compound, and when does the model
internalize them? *A PAC Theory of Post-Training: Feasibility, Compounding, and Internalization.*
[arXiv:2612.02327](https://arxiv.org/abs/2612.02327), under review at Annals of Mathematics and Artificial Intelligence.
