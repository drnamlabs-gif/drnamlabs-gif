# Machine discovery of laws

2025 to 2026 · **Role: sole author** (method, models, search, evaluation)

[← back to all projects](../README.md)

## The problem

Symbolic regression and LLM-based discovery systems search for a formula that fits data. A real discovery has to be
new relative to what a field knew at the time, and a large language model has already read the answer. These
projects build search that is restricted to a field's own vocabulary at a fixed date.

## Sub-projects

### Learning the grammar of a field to search for its laws

A transformer reads the laws a field had stated, writes the field's grammar as a short program, and a search ranks
candidate laws by how many bits they cost to state in that grammar.

- Given only the radiation laws known before October 1900, the shortest law it finds is **Planck's law**, and it fits
  the real measurements published that month.
- Adding Planck's law to the vocabulary as one word makes **Einstein's 1907 law of specific heat** short; removing it
  makes that law hard to find.
- Preprint: [drnamlabs.com/papers/zeitgeist.pdf](https://drnamlabs.com/papers/zeitgeist.pdf), under review at Machine
  Learning (Springer). Code is private until publication.

### [DevoFormer](https://github.com/drnamlabs-gif/devoformer): a grammar as the genome, a transformer as development

A pretrained, frozen transformer develops expressions inside a grammar that acts as a mask over its output tokens, so
a new grammar needs no training. On 133 SRBench ground-truth problems (Feynman and Strogatz, no noise, 2,000
evaluations, one seed):

| Method | Exact recovery |
| --- | --- |
| **DevoFormer, evolved grammars** | **83** |
| Same transformer, beam search of width 64 | 71 |
| Operon | 22 |
| Grammatical evolution | 22 |
| PySR | 3 |

Code, weights, results and technical report are public.

### [relocating-nonlinearity-data](https://github.com/drnamlabs-gif/relocating-nonlinearity-data): what genetic programming has to evolve

How a downstream learner changes what genetic programming must evolve. [arXiv:2610.09347](https://arxiv.org/abs/2610.09347),
accepted in Swarm and Evolutionary Computation (in press).
